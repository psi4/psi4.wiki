Currently Psi4 heavily uses the global space to define how methods run. In order to facilitate more complex methodology sequences and, in general, have more control over a given calculation we are proposing a series of fundamental changes. To begin, let us first observe how a single `energy('SCF')` call works. 

```
energy('SCF')   -> lib/python/driver.py: def energy
def energy      -> lib/python/proc.py: def scf_helper
def scf_helper  -> psi4.scf(precallback, postcallback)
```

```C++
src/bin/psi4/python.cc

double py_psi_scf_callbacks(PyObject *precallback, PyObject *postcallback)
{
    py_psi_prepare_options_for_module("SCF");
    if (scf::scf(Process::environment.options, precallback, postcallback) == Success) {
        return Process::environment.globals["CURRENT ENERGY"];
    }
    else
        return 0.0;
}

```

```C++
src/bin/scf/main.cc

scf = boost::shared_ptr<Wavefunction>(new RHF(options, psio));

// Skipping a few layers for clarity.

HF::HF(Options& options, boost::shared_ptr<PSIO> psio)
    : Wavefunction(options, psio),   // <--- Wavefunction is first created here.
      nuclear_dipole_contribution_(3),
      nuclear_quadrupole_contribution_(6)
{
    common_init();
}

```
This is shown to make the following points 1) this sequence is relatively complex, 2) we obtain global options from several disparate places, and 3) 
As we can see here we query global options in several disparate places and the `src/bin/psi4/python.cc` function is likely extraneous as the return of these functions is not consistent. This creates some confusion in exactly what is going into a given calculation and as there can only be a single global wavefunction at a time this is somewhat limiting.


Lets also look at the last step of a correlated wavefunction:
```C++
src/bin/fnocc/fnocc.cc

boost::shared_ptr<FrozenNO> fno(new FrozenNO(Process::environment.wavefunction(),options));

// Setup and run FNOCC

wfn = (boost::shared_ptr<Wavefunction>)fno;
Process::environment.set_wavefunction(wfn);

return Success;
```

Here we grab the global wavefunction again and set the constructed wavefunction as global. The original global wavefunction is completely discarded and we are losing data that is both relatively small and potentially useful for future methods.


***
## Proposal
* Wavefunctions are immutable to all functions besides the code that generates them.
* All methods that use wavefunction information should take a Wavefunction and return a Wavefunction.
* The returned Wavefunction can (and probably should) be of a derived class.
* Wavefunctions *should* first be initialized and have a separate `compute` call to run the method.
* Python-side `energy` function should always return a python float:
    * `psi4.energy('SCF', wfn=None, options=None, return_wfn=False)`
        * `wfn=None` means not initialized (i.e., start from the beginning with SCF guess)
        * `options=None` means grab `P::e.options` since we're not messing (much) w/options at present
        * `return_wfn=False` means do as Psi4 currently does and return E, not Wfn
    * The `energy` function can accept wavefunctions and options objects and additionally return the wavefunction itself if requested.
    * If the wavefunction is not returned in this particular example it will currently be garbage collected.
* Similar to energy; gradient, Hessian, frequency, opt, etc calls should be similarly adapted.
* The Wavefunction base class is not a general storage area. We believe only the following parts are necessary:
    * Molecule
    * Primary Basis (Auxiliary basis?)
    * Orbitals
    * Orbital spaces (Should either be greatly enhanced or removed)
    * Density Matrices
    * Gradient
    * _LAB: Hessian, not frequencies (future)_
    * _LAB: psivars and psiarrays in Wavefunction?_
    * _LAB: If modules take in and emit wfns, need some rules on absorbing into emitted wfn any info from input wfn that is (a) still valid and (b) strongly influences emitted wfn. (I.e., for `ret_wfn = detci(wfn=SCFwfn)` (equiv to detci w/`bypass_scf=True` at present) and `ret_wfn = hf(wfn=GUESSwfn)`, former `ret_wfn` should have SCF info from input arg while latter needn't.)_
* The global options object is only mutable by the input script, local copies should be passed to methods. (future)


***
## Example CASSCF computation with CISD NO starting guess

_LAB: `E, wfn` returns in block below or just `wfn`?_ 
```python

rhf_energy, rhf_wfn = energy('SCF', return_wfn=True)

# Here we could do OMP2 or many other orbital guesses.
cisd_energy, cisd_wfn = energy('CISD', rhf_wfn, return_wfn=True)
cisd_wfn.compute_nos()

casscf_energy, casscf_wfn = energy('CASSCF', cisd_wfn, return_wfn=True)
casscf_wfn.opdm("A").print_out() # Print the alpha OPDM

```

From the `energy` function the call is:
```
energy('SCF')   -> lib/python/driver.py: def energy
def energy      -> lib/python/proc.py: def run_detci
```
```python
lib/python/proc.py

def run_detci(name, wavefunction, options, **kwargs):

    # Options/SCF setup
    if wavefunction == None:
        ref_wfn = psi4.wavefunction() # Grab from globals
        scf_helper(ref_wfn) # Check if we need to first run SCF
    if options == None:
        opt = psi4.options()

    ciwfn = psi4.CIWavefunction(ref_wfn, opt)
    ciwfn.compute_energy()
    return ciwfn
```

_LAB: check this sentence for clarity. did you mean "Obviously not all methods are not currently set up or cannot be set up to run this simply"?_
Obviously not all methods are not setup or can be setup to be run this simply.



***
## Questions
* How do we pass JK, DFERI, LibTrans, etc objects?
* We apparently do not use the Success/Failure tags C-side. Do they have a use?
* How do we check if SCF has been run for post-SCF methods.
* Who actually makes the base wavefunction?

## More unrelated questions for today
* Shall we use a Dimensions dictionary instead of hard-coded labels in wfn?
* Can we ever have SOCC orbitals not in MR active space? E.g., SOCC on ligand end of system where MR is needed on different spatial region.
* FAE mentioned a script/code that would convert different representations of orbital spaces. May we have that?
