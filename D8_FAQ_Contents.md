---
###<a name="cmakevaroptcxx"></a>How to choose CMake variables for a non-vital non-Fortran module


Two Signals:

* ``ENABLE_CHEMPS2`` means the user wants this code built. Build will fail if can’t build the code. If non-vital, fails with instructions on how to disable.

* ``CHEMPS2_ROOT`` means try to use an existing system build of code to link into Psi4. If existing system not found or unsuitable, builds internal.


---
### <a name="valgrindpsi"></a> How to use ``valgrind`` with Psi4

When you naively use Valgrind with Psi4, you're likely to get incomprehensible mess of garbage or it may just crash with a boost overflow error. This happens because the boost python layer looks really really bad as far as Valgrind is concerned, i.e. it looks like a ton of memory leaks.  It really isn't, so we want to ignore all such errors/warnings. Valgrind has a mechanism for this in the way of suppression files.  Calling Valgrind as:

```bash
valgrind --suppressions=<file_name>
```

will run valgrind with the suppression file located on disk at "file_name". Lucky for you, Psi4 comes with such a suppression file at [``$top-level-psi4-dir/lib/valgrind-python.supp``](../blob/master/lib/valgrind-python.supp). This should remove all the boost python errors.
 
The other error, boost overflow error arises from ``src/lib/libmints/sieve.cc`` where the inverse
of the complementary error function is being called.  The internet seems to claim that this is a
bug the arises only in debugging mode and has something to do with the exponent boost chooses for
the default zero tolerance.  Anyways, commenting out lines 47 to 49, for valgrind purposes, should
allow you to run valgrind.  The consequence of commenting out these lines are you get no integeral
screening, so make sure you uncomment them when you actually run.

