Developers
----------

* ``MAJOR.minor.patch``
  * ``MAJOR`` currently = 0, next paper = 1
  * ``minor`` increment by making a tag (see below) of MAJOR.minor at any commit of medium or higher import
  * ``patch`` bug fixes or minor contributions, auto-incremented at each commit

* Whenever make commit of moderate import (such that you might want to tell someone to get version x.x or higher for a feature), make a tag for that commit.
  * Use annotated tags. Don't put the "v" for version only label. MAJOR.minor ONLY!
      <pre>>>> git tag -a 0.14 -m 'now with ECPs'</pre>

  * Tags don't get pushed along with commits. You'll have to push them yourself.
      <pre>>>> git push origin [tagname]</pre>

  * See existing tags with ``describe``
      <pre>
      >>> git describe
      0.14
      # make two commits beyond tag
      >>> git describe
      0.14-2-g24242c3
      </pre>

* ``conda-build`` uses tags and ``git describe --tags`` results to form a version label uniting an orderable version number and git hashes.
  * ``linux-64/psi4-0.1.5-py27_gb0c872d.tar.bz2``
  * ``0.1`` is latest tag
  * ``5`` is number of commits since latest tag
  * ``py27`` built with python 2.7
  * ``g`` git repository, not mercurial, etc.
  * ``b0c872d`` is the shortened git hash
   