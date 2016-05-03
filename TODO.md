## Polishing and Cleanup of Psi4 Prior to Release

### Development Team
- [ ] **Fix failing test cases (or remove if they cannot be fixed)** 
  - [x] [120](https://github.com/psi4/psi4public/issues/120) (fnocc1, intermittent failures)
  - [x] [121](https://github.com/psi4/psi4public/issues/121) (fnocc2, intermittent failures)
  - [x] lingering fnocc issues
    - CDS will investigate why long int works and ULI don't (by which fnocc2 test case was closed)
    - Brandon will produce failing example input
  - [x] [122](https://github.com/psi4/psi4public/issues/122) (Ryan)
  - [x] [123](https://github.com/psi4/psi4public/issues/123)
  - [x] [124](https://github.com/psi4/psi4public/issues/124)
  - [x] [125](https://github.com/psi4/psi4public/issues/125)
  - [x] [126](https://github.com/psi4/psi4public/issues/126)
  - [x] [127](https://github.com/psi4/psi4public/issues/127)
  - [x] [128](https://github.com/psi4/psi4public/issues/128)
  - [x] [129](https://github.com/psi4/psi4public/issues/129) (frac, reduce number of points along curve)
  - [x] [130](https://github.com/psi4/psi4public/issues/130) (cc54, see if it fails again)
  - [x] [132](https://github.com/psi4/psi4public/issues/132)
  - [x] [133](https://github.com/psi4/psi4public/issues/133) 
  - [x] [138](https://github.com/psi4/psi4public/issues/138) (mrcc-optfreq, Brandon)
  - [ ] [168](https://github.com/psi4/psi4public/issues/168) (pywrap-freq-e-sowreap, remove from make tests) (Lori)
  - [x] [190](https://github.com/psi4/psi4public/issues/190) (various dfomp tests)
  - [x] EFP energy test cases 
- [x] Deprecate initializing modules from Process::Environment::Wavefunction.  Pass wavefunction objects into modules instead (Daniel Smith)
- [x] Remove transqt and transqt2
- [x] Remove unused/attic code
- [x] Remove libchkpt
- [x] As many of the [1.0 Milestones](https://github.com/psi4/psi4public/milestones/1.0.0) as possible (e.g., PCM-UHF fails to converge, Finalize ChemPS2, etc.)
    - [x] make sure (dirty) isn't in the outfile header along with the git info. It's not supposed to be there when the source clone is clean.
    - [x] make sure Additional authors gets additionally populated in code and also website
    - [x] update copyright anywhere to 2016
    - [x] new set of output.ref
- [x] Delete/update obsolete build information (INSTALL.rst, INSTALL_CMAKE).  See email chain CDS 8/13/15 for more related to-do
- [x] Incorporate upgraded CI code and new DF-MCSCF code (Daniel Smith)
- [ ] Update capabilities list and associated driver wrapper functions
  - [x] Ugur's DF/CD-MP3 code
  - [ ] UHF DF-MP2 [117](https://github.com/psi4/psi4public/issues/107)
  - [x] review energy argument names for occ/dfocc methods
- [x] Check with Ugur about any new features he's added
- [x] Review and prioritize existing Git Issues
- [x] Create release notes
- [x] Tickets marked [confirm-or-deny](https://github.com/psi4/psi4public/labels/confirm-or-deny) need user (as opposed to developer) experience
- [ ] R/U/RO HF/KS settle discussion in [103](https://github.com/psi4/psi4public/issues/103) also touched upon in [priv101](https://github.com/psi4/psi4/issues/101) about going to ``reference`` ``R``, ``RO``, ``U``, ``CU``, or ``auto`` that chooses according to mol and mtd. also removing energy/grad/freq arguments ``rhf``, ``uhf``, ``rohf``. Agreement summarized in [117](https://github.com/psi4/psi4public/issues/117)  **AJ** [118](https://github.com/psi4/psi4public/issues/118)
- [x] Record SAPT terms as PSI variables (Jerome)
- [ ] Record SAPT total interaction energies as PSI variables for methods introduced in Trent's paper (sSAPT, deltaMP2, etc.) (Lori) [37](https://github.com/psi4/psi4public/issues/37)
- [ ] Get Psi to print the name of the aux basis it is using (Lori)
- [ ] Stop or warn if using a nonsensical fitting basis set (e.g., fallback QZ fitting basis not ok if primary set is 6Z) (Lori)
- [ ] Fix PK algorithm for conventional SCF (Jerome)
- [x] Split quicktests into quick and medium tests for faster quick tests (Sam, York)


### Documentation and Usability Team
- [ ] Fix examples in user manual that do not actually run (David, Lori) [149](https://github.com/psi4/psi4public/issues/149)
- [ ] Document how to create a user-defined basis set (Lori) [43](https://github.com/psi4/psi4public/issues/43)
- [x] Decide what version number we're working toward. [Notes](https://github.com/psi4/psi4public/wiki/Versioning) and in particular, first [reference therein](http://semver.org/) *Resolution: use versioning as described in Notes*
- [x] Review what docs go where. build-docs on wiki? class-docs in doxygen? all else in sphinx?
- [X] Review binary installation instructions at [here](http://psicode.org/psi4manual/master/conda.html#quick-installation) (Dom)
- [x] Review cmake build instructions at [here](https://github.com/psi4/psi4public/wiki) (Dom)
- [ ] Look through entire users' manual for any obsolete / incorrect / incomplete information [109](https://github.com/psi4/psi4public/issues/109) [116](https://github.com/psi4/psi4public/issues/116)
      - [x] Review first half of manual for clarity (Mutasem)
      - [x] Review second half of manual (theoretical methods and later) for clarity (Jeff)
      - [x] Review all test cases in manual for accuracy (Trent) [149](https://github.com/psi4/psi4public/issues/149)
      - [x] Ensure short introductions to theory and associated references are in manual (Wallace)
      - [ ] Review Programmers' Manual part of manual
      - [ ] update post-wfn-pass
- [ ] Complete updates to psi4public wiki regarding any user or compilation information
- [x] Provide input for Website team regarding organization and content of user forums
- [ ] Finalize CheMPS2 integration [150](https://github.com/psi4/psi4public/issues/150) (get working in binary, and add Interfaces page to documentation)
- [x] Add documentation and test case for frozen cartesian optimizations (Rollin)
- [x] Add QM/MM documentation (Andy)
- [x] Make sure X2C is documented (Francesco, Prakash, or Wallace - target for mid-Dec)

### Website Team
- [x] Overall review of website; make it up-to-date and user-friendly
- [x] Review documentation auto-build system *Resolution: now documented at https://github.com/psi4/psi4meta*
- [x] Review binary auto-build and distribution system
- [x] Review github feed -> website automatic update system *Resolution: now documented at https://github.com/psi4/psi4meta*
- [x] Review PsiNet role and tasks
- [x] Review / decommision obsolete websites that may confuse people Googling psi4 (we recently had a query about MPI in Psi4 based on sirius pages) [112](https://github.com/psi4/psi4public/issues/112)
- [x] Set up user forums
- [x] Add user forum link to navigation panel in upper right of psicode.org
- [x] Develop announcements of the release
      - [x] Create YouTube Channel and link from psicode.net
      - [x] Create video introducing Psi4 to users
      - [x] Create video introducing Psi4 to developers
      - [x] Create tutorial videos

As time allows
---
* [x] Make PCMsolver an externally-detectable module (Roberto)
* [ ] Review coverage of test cases. [108](https://github.com/psi4/psi4public/issues/108)
* [ ] Python 3 compatibility [priv86](https://github.com/psi4/psi4/issues/86), [110](https://github.com/psi4/psi4public/issues/110), [111](https://github.com/psi4/psi4public/issues/111) (Daniel Smith)
* [ ] Make CI code work same as CC code in terms of property analysis user input (Daniel Smith)
* [ ] Minor tweaks to usability (parser improvements, etc.) [114](https://github.com/psi4/psi4public/issues/114)
* [ ] Complete updates to psi4public wiki regarding developer information
* [ ] Test CUHF and update manual based on findings
* [x] Complete libEFP energies [115](https://github.com/psi4/psi4public/issues/115)
* Resolve whether or not there is a bug in ROHF updates
* Review status of stability analysis code; finish for RHF->RHF, UHF->UHF, ROHF->ROHF, and RHF->UHF if possible
* [x] RHF and UHF QCSCF code completed (Daniel Smith)
* [x] Fix bug in ROHF QCSCF code (Hessian seems off)
* [ ] Mac binary distribution [49](https://github.com/psi4/psi4public/issues/49)
* [ ] Implement one-step DF-MCSCF (Daniel Smith and David)
* [x] Find bug in FNO-DF-CCSD(T) for large cases on i7-5930K [209](https://github.com/psi4/psi4public/issues/209)

### 19 Apr 2016
Notes for the meeting
* Everyone work from a branch on a fork of psi4/psi4 (https://github.com/psi4/psi4/wiki/1_Obtaining#forkpsi4public)
* If you're working on docs, make sure your `sphinx-build --version` is >=1.1 and <1.4 . `conda install sphinx=1.3`
* If your commit should close a ticket 999, include `usual commit message fixes psi4/psi4#999`
* Shout if you notice anything in docs that looks like it ought to be clickable but isn't clicking
* Note that I'm marking all of these [1.0.0 milestone](https://github.com/psi4/psi4/milestones/1.0.0) for sorting convenience, but some are less pressing and more for variety of skill levels.
* If inspired to rework method pages, model table is http://psicode.org/psi4manual/master/occ.html#id33
* [x] [109](https://github.com/psi4/psi4/issues/109) Jerome
* [ ] [149](https://github.com/psi4/psi4/issues/149)
* [ ] [179](https://github.com/psi4/psi4/issues/179) DGAS (scheduled for closure)
* [x] [213](https://github.com/psi4/psi4/issues/213) DGAS
* [x] [216](https://github.com/psi4/psi4/issues/216) Evangelista
* [x] [249](https://github.com/psi4/psi4/issues/249) Jeff
* [x] [349](https://github.com/psi4/psi4/issues/349) Lori
* [ ] [350](https://github.com/psi4/psi4/issues/350) bumped to 1.1
* [x] [351](https://github.com/psi4/psi4/issues/351) Lori
* [x] [352](https://github.com/psi4/psi4/issues/352) Lori
* [x] [353](https://github.com/psi4/psi4/issues/353) Brandon
* [ ] [355](https://github.com/psi4/psi4/issues/355) Jet bumped to 1.1
* Unticketed
  * [ ] Testing gdma(), pcmsolver(), chemps2() Trent
  * [ ] Testing sapt psivars (esp. component sums) Lori
  * [x] main capabilities table Lori (still need crawford response)
  * [ ] sos-mp2 seems to have shifted energies
  * [ ] dftd3 is refusing to run occasionally `env=lenv` problems, it seems
  * [ ] revamp docs for rearranged driver, impaired cbs
  * [ ] cbs_wrapper needs merging by afternoon 4 May, so LAB can build binaries for workshop 5 May (not totally necessary. we can tell them this one line changes in future.)
  * [ ] test and update psi4webmo interface for 1.0 (maybe Brandon)
* [ ] [356](https://github.com/psi4/psi4/issues/356) DGAS (scheduled for closure)
* [x] [357](https://github.com/psi4/psi4/issues/357) DGAS
* [x] [238](https://github.com/psi4/psi4/issues/238) Ryan
* [x] LAB has a bug report on Lithium with SCF to investigate if you'd rather not do docs
* [x] Get executive decision on [279](https://github.com/psi4/psi4/issues/279). LAB favors no change.
* [ ] Get executive decision on Others section of http://psicode.org/psi4manual/master/basissets_byelement.html . Are some of these too close to widespread abbreviations of common basis sets or abbreviations that molpro allows? Shall we rename?
* [x] CDS: move your green caution block http://psicode.org/psi4manual/master/tutorial.html#geometry-optimization-and-vibrational-frequency-analysis to thermo.rst?
* [x] DGAS: check hessian example [2], gradient example [1] for numpy correctness
* [x] TDC: does test case cc5 really need 12gb? max memory of test suite otherwise is 1gb
* [x] JG: are there any more SAPT-ct versions needed? => No, we have all of them already.