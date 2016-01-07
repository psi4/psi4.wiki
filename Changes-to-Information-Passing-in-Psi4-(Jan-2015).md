# Changes to Information Passing in Psi4 (Jan 2015)

***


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

Lets also look at the last step of a correlated wavefunction:
```C++
src/bin/fnocc/fnocc.cc

boost::shared_ptr<FrozenNO> fno(new FrozenNO(Process::environment.wavefunction(),options));

// Setup and run FNOCC

wfn = (boost::shared_ptr<Wavefunction>)fno;
Process::environment.set_wavefunction(wfn);

return Success;
```


***
Proposal


***
## Rules
* Wavefunctions are immutable to all functions besides the code that generates them.
* The Wavefunction base class is not a general storage area
    * Molecule
    * Primary Basis
    * Orbitals (and orbital spaces?)
    * Density Matrices
* The global options object is only mutable by the input script, local copies should be passed to methods (future).




