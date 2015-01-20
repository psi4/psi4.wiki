Git offers the possibility of splitting one project into many subprojects, each living in its own repository and undergoing development separately. The superproject tracks a __single commit__ (not a branch!) for each of the subprojects. Whenever a subproject is updated, the superproject maintainer can decide to update it or not. [Here](https://chrisjean.com/2009/04/20/git-submodules-adding-using-removing-and-updating/) you can find a nice tutorial on submodules.

This gives a lot of flexibility, e.g. when developing a new interface with an external library. It is especially convenient when coupled to the external project module of CMake.

## Adding submodules as CMake external projects

First of all, we have to set up the submodule on the Git side. Let us take the [PCMSolver project](https://github.com/PCMSolver/pcmsolver) as an example. The project is hosted at `https://github.com/PCMSolver/pcmsolver` and we want to clone it into the `external/pcmsolver` directory:

    git submodule add https://github.com/PCMSolver/pcmsolver external/pcmsolver

Issuing a `git status`, we will notice:

    On branch master
    Your branch is up-to-date with 'origin/master'.

    Changes to be committed:
      (use "git reset HEAD <file>..." to unstage)

	   new file:   .gitmodules
	   new file:   external/pcmsolver

We can now `git commit` and half of the work is done. Git now knows how to fetch the external project. It remains to instruct CMake on how to configure and build it.
Depending on how the external module should interact with Psi you will need to add some lines to one or more `CMakeLists.txt` file. In the case of our example `PCMSolver`, we need to modify the root `CMakeLists.txt` and the one in `src/lib/libpcm`.
The additions to the root `CMakeLists.txt` look like:

    if(ENABLE_PCMSOLVER)
       find_package(ZLIB)
       if(NOT ZLIB_FOUND)
          set(ENABLE_PCMSOLVER OFF)
          message(STATUS "Polarizable Continuum Model via PCMSolver DISABLED")
          message(STATUS " PCMSolver dependencies NOT satisfied:")
          if(NOT ZLIB_FOUND)
             message(STATUS "  - install Zlib development libraries")
          endif()
       else()
          fortran_enabler()
          add_definitions(-DHAVE_PCMSOLVER)
          message(STATUS "Polarizable Continuum Model via PCMSolver ENABLED")
          link_directories(${PROJECT_BINARY_DIR}/external/lib)
          # PCMSolver needs Fortran libraries 
          if(CMAKE_CXX_COMPILER_ID MATCHES GNU OR CMAKE_CXX_COMPILER_ID MATCHES Clang)
             set(PCMSOLVER_LIBS pcm getkw gfortran quadmath ${ZLIB_LIBRARIES})
          else() # Intel case
             set(PCMSOLVER_LIBS pcm getkw ifcore imf ${ZLIB_LIBRARIES})
          endif()
          set(PSILIB ${PSILIB} psipcm ${PCMSOLVER_LIBS})
       endif()
       set(PCMSOLVER_PARSE_DIR ${EXTERNAL_PROJECT_INSTALL_PREFIX}/bin)
    endif()

The module is configured and built only it the `ENABLE_PCMSOLVER` variable is set, either _via_ the `setup` script or passing it directly to CMake. The additional dependency on `zlib` introduced by the module is checked. Notice that configuration of the module is skipped if the dependency is not satisfied, a warning is printed out if that is the case.
The `CMakeLists.txt` file in `src/lib/libpcm` is structured as follows:

    if(ENABLE_PCMSOLVER)
       set(PCMSOLVER_TESTS ON)
       get_filename_component(ZLIB_ROOT ${ZLIB_LIBRARIES} PATH)
       # PCMSolver does not know profile
       if(CMAKE_BUILD_TYPE MATCHES "profile")
          set(PCM_BUILD_TYPE "release")
       else()
          set(PCM_BUILD_TYPE ${CMAKE_BUILD_TYPE})
       endif()
       list(APPEND PCMSolverCMakeArgs
           -DCMAKE_BUILD_TYPE=${PCM_BUILD_TYPE}
           -DCMAKE_INSTALL_PREFIX=${PROJECT_BINARY_DIR}/external
           -DCMAKE_Fortran_COMPILER=${CMAKE_Fortran_COMPILER}
           -DEXTRA_Fortran_FLAGS=${PCM_EXTRA_Fortran_FLAGS}
           -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
           -DEXTRA_C_FLAGS=${PCM_EXTRA_C_FLAGS}
           -DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}
           -DEXTRA_CXX_FLAGS=${PCM_EXTRA_CXX_FLAGS}
           -DENABLE_CXX11_SUPPORT=${ENABLE_CXX11_SUPPORT}
           -DPARENT_INCLUDE_DIR=${PROJECT_BINARY_DIR}/external/include
           -DPARENT_DEFINITIONS=${PARENT_DEFINITIONS}
           -DEIGEN3_ROOT=${EIGEN3_ROOT}
           -DDISABLE_EIGEN_OWN=${DISABLE_EIGEN_OWN}
           -DENABLE_EIGEN_MKL=${ENABLE_EIGEN_MKL}
           -DPARENT_BINARY_DIR=${PROJECT_BINARY_DIR}
           -DBOOST_INCLUDEDIR=${BOOST_INCLUDE_DIRS}
           -DBOOST_LIBRARYDIR=${BOOST_LIBRARIES}
           -DENABLE_64BIT_INTEGERS=${ENABLE_64BIT_INTEGERS}
           -DENABLE_TESTS=${PCMSOLVER_TESTS}
           -DZLIB_ROOT=${ZLIB_ROOT}
           -DPYTHON_INTERPRETER=${PYTHON_EXECUTABLE}
          )

       if(PCMSOLVER_TESTS)
          add_external(pcmsolver "${PCMSolverCMakeArgs}" ${CMAKE_CTEST_COMMAND})
       else()
          add_external(pcmsolver "${PCMSolverCMakeArgs}")
       endif()

       link_directories(${EXTERNAL_PROJECT_INSTALL_PREFIX}/lib
                        ${EXTERNAL_PROJECT_INSTALL_PREFIX})

       include_directories(${CMAKE_BINARY_DIR}/external/include
                           ${CMAKE_BINARY_DIR}/external/include/eigen3/include/eigen3)
       set(PCMSOLVER_PARSE_DIR ${EXTERNAL_PROJECT_INSTALL_PREFIX}/bin)
       configure_file(${CMAKE_SOURCE_DIR}/lib/python/pcm_placeholder.py.in 
                      ${CMAKE_SOURCE_DIR}/lib/python/pcm_placeholder.py)
    endif()

We are here using the `add_external` macro (defined in `cmake/ConfigExternal.cmake`) to correctly set up CMake for the external module.
This macro takes three arguments:

    add_external(_project_name _external_project_cmake_args _testing_command)

* `_project` is the name of the external project. This has to be the same as the name of the subdirectory    in `external` where the project was cloned.
* `_external_project_cmake_args` is a list of `-D...` options. These will be passed to the external module CMake system;
* `_testing_command` is the command that CMake will use to test the submodule **before** it is installed. **If testing fails, Psi compilation will be aborted** Submodules testing can be skipped by **not** passing a third argument.

Finally, make sure that:

* linking of the resulting library is properly managed in Psi CMake system;
* if any library in Psi depends on the external module, dependencies are properly handled. For example: `add_dependencies(psipcm pcmsolver)`


## Removing submodules

Removing a submodule requires following the steps outlined [here](http://stackoverflow.com/a/1260982)