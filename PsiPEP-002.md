# Building and Distributing Add-ons

### Goals and Constraints

* Binary must be as foolproof as possible. Techniques:
  * static linking of MKL, esp. of _non_-Redistributables
  * static linking of system libraries (libg++, libgcc, libc) where possible
  * resolving symbols to reasonably old libc
  * current (pre-1.0.0) status; glibc >= 2.7

    ```bash
>>> ldd bin/psi4
	linux-vdso.so.1 =>  (0x00007fffc4dfe000)
	libutil.so.1 => /lib64/libutil.so.1 (0x00007f91a8400000)
	libm.so.6 => /lib64/libm.so.6 (0x00007f91a80fe000)
	librt.so.1 => /lib64/librt.so.1 (0x00007f91a7ef6000)
	libdl.so.2 => /lib64/libdl.so.2 (0x00007f91a7cf1000)
	libpython2.7.so.1.0 => /theoryfs2/ds/cdsgroup/psi4-install/miniconda/envs/p4bin/bin/../lib/libpython2.7.so.1.0 (0x00007f91a790e000)
	libpthread.so.0 => /lib64/libpthread.so.0 (0x00007f91a76f2000)
	libc.so.6 => /lib64/libc.so.6 (0x00007f91a7330000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f91a862a000)
     ```
* Binary should be as full-featured, not lean-featured, wrt addons for users
* Plugins should be accessible via the binary executable, to be helpful for new developers
* Developers should have both efficient compile and full-featured build. (It does no good for developers to keep getting vexed at addon build problems, disabling the addon, and never seeing if it plays well with development code.)
* Most of an addon code should remain outside the Psi4 repo for the developer to maintain, enhance features, & interface elsewhere
* As much as possible, developers and users should be using the same built code
* When multiple approximately equal paths, follow the anaconda rut
* Dynamically linking pieces we can ship with isn't nearly so bad as dynamically linking system/gcc/gxx/mkl libraries that may not be present or may conflict btwn native and shipped

### 