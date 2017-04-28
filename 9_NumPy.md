# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

NumPy module
============

In Psi4, [NumPy](www.numpy.org) performs array manipulations in the Python driver.

### <a name="notes"></a>Notes

* Dependency Status: Required

* #####<a name="nomodulenumpy"></a> How to fix error ``ImportError: No module named numpy``

  NumPy is not a build requirement for Psi4, so there's no need to specify it in setup or CMake configuration. NumPy _is_ a runtime requirement for Psi4, though, so install it through whatever package manager you prefer. It should be available through `import numpy` from whatever python interpreter has been embedded into Psi4.

* Packages to install for specific OS or package managers:

  * Conda ``numpy`` (``conda install numpy``)
  * Fedora ``numpy`` (``sudo yum install numpy``)
  * Ubuntu ``python-numpy`` (``sudo apt-get install python-numpy``)

---