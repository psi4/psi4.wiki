* **Fix failing test cases (or remove if they cannot be fixed)**
* Decide what version number we're working toward. [Notes](https://github.com/psi4/psi4public/wiki/Versioning) and in particular, first [reference therein](http://semver.org/)
* Update capabilities list and associated driver wrapper functions
  * Ugur's DF/CD-MP3 code
  * UHF DF-MP2 [117](https://github.com/psi4/psi4public/issues/107)
  * R/U/RO HF/KS settle discussion in [103](https://github.com/psi4/psi4public/issues/103) also touched upon in [priv101](https://github.com/psi4/psi4/issues/101) about going to ``reference`` ``R``, ``RO``, ``U``, ``CU``, or ``auto`` that chooses according to mol and mtd. also removing energy/grad/freq arguments ``rhf``, ``uhf``, ``rohf``.
* Review what docs go where. build-docs on wiki? class-docs in doxygen? all else in sphinx?
* Review documentation auto-build system
* Review github feed -> website automatic update system
* Review binary auto-build and distribution system
* Review binary installation instructions
* Review PsiNet role and tasks
* Status of PCMsolver, should we be trying to build it?
* Review cmake build instructions
* Review / decommision obsolete websites that may confuse people Googling psi4 (we recently had a query about MPI in Psi4 based on sirius pages)
* Set up user forums
* Look through entire users' manual for any obsolete / incorrect / incomplete information
* Complete updates to psi4public wiki regarding any user or compilation information
* Review coverage of test cases. [108](https://github.com/psi4/psi4public/issues/108)

As time allows
---

* Complete updates to psi4public wiki regarding developer information
* Test CUHF and update manual based on findings
* Resolve whether or not there is a bug in ROHF updates
* Review status of stability analysis code; finish for RHF->RHF, UHF->UHF, ROHF->ROHF, and RHF->UHF if possible
* Review status of QCSCF code and incorporate if possible (time-consuming improvements can go in updates)
* Review status of MCSCF code; get a stable version into release (future improvements can go in updates)
