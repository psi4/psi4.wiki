# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

---
### <a name="minutetests"></a> How to run a minute's worth of tests

When you want to do a very minimal test of the build _and have [CTest](9_CMake) installed_, the following command can be useful.

```bash
>>> ctest -L tutorial
```

---
### <a name="subsettests"></a> How to run a subset of tests

[CTest](9_CMake) allows flexibly partitioned running of the test suite. In the examples below, _testname_ are regex of [test names](../blob/master/tests), and _testlabel_ are regex of labels (e.g., ``cc``, ``sapt``, ``mints``, ``libefp``).

* Run tests in parallel with ``-j`` flag. For maximum parallelism: ``make -j`getconf _NPROCESSORS_ONLN` ``
* Run about a third of the tests, the in-aptly named _quicktests_: ``ctest -L quicktests``
* Run tests matching by name: ``ctest -R testname``
* Run tests excluding those by name: ``ctest -E testname``
* Run tests matching by label: ``ctest -L testlabel``
* Run tests excluding those by label: ``ctest -LE testlabel``

---
### <a name="testsoutput"></a> How to see ``ctest`` testing errors

```bash
>>> ctest
 Test project /your/path/2/psi4/build/directory/tests
    Start 248: tu1-h2o-energy
1/2 Test #248: tu1-h2o-energy ...................   Passed    1.73 sec
     Start  6: cc1
2/2  Test  #6: cc1 ..............................***Failed    0.07 sec
...
```

When ``ctest`` reports that some (or all) tests have failed, look in your build directory for file `$objdir/tests/Testing/Temporary/LastTest.log` or `$objdir/tests/Testing/Temporary/LastTest.log.tmp`, depending on whether the last test was interrupted and a few other factors. Either way, this file should contain CMake's testing output, as well as everything that was printed to the screen.

---


