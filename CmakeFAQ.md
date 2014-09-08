Dummy
=====

Problem: Upon executing ``configure.cmake``, you get (``subprocess`` is the key clue):

    Traceback (most recent call last):
      File "../configure.cmake", line 290, in <module>
        execute(args)
      File "../configure.cmake", line 15, in execute
        process = subprocess.Popen(command)
      File "/Users/johndoe/anaconda/lib/python2.7/subprocess.py", line 710, in __init__
        errread, errwrite)
      File "/Users/johndoe/anaconda/lib/python2.7/subprocess.py", line 1327, in _execute_child
        raise child_exception
        OSError: [Errno 2] No such file or directory

Solution: The ``cmake`` executable is not in your path. 

---

Problem: