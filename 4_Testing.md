---
### <a name="minutetests"></a> How to run a minute's worth of tests

When you want to do a very minimal test of the build _and have [CTest](9_CMake) installed_, the following command can be useful.

```bash
>>> ctest -L tutorial
```

---
### <a name="subsettests"></a> How to run a subset of tests

[CTest](9_CMake) allows flexibly partitioned running of the test suite. In the examples below, _testname_ are regex of [test names](../blob/master/tests), and _testlabel_ are regex of labels (e.g., ``cc``, ``sapt``, ``mints``).

* Run tests in parallel with ``-j`` flag. For maximum parallelism: ``make -j`getconf _NPROCESSORS_ONLN` ``
* Run about a third of the tests, the in-aptly named _quicktests_: ``ctest -R quicktests``
* Run tests matching by name: ``ctest -R testname``
* Run tests excluding those by name: ``ctest -E testname``
* Run tests matching by label: ``ctest -L testlabel``
* Run tests excluding those by label: ``ctest -LE testname``

