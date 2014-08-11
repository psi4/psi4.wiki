<a name="Top">

****
PAGE UNDER CONSTRUCTION.  Please check back later.
****

####Table of Contents
1. [What is MPI?] (#intro)
2. [Proposed Changes](#changes)
3. [Printer Object](#printer)
4. [WorldComm Object](#worldcomm)
5. [What an MPI developer needs to know](#MPI)
6. [What a non-MPI developer needs to know](#noMPI)

<a name="intro"/>
## What is MPI?

Before we get to the title question let us define some terminology (for the computer nerds out there, yes, I realize what I am saying is a simplification).  A typical supercomputer can be thought of as a series of computers that have been networked together.  Each computer is typically termed a node, and each processor is termed a core.  Each node (computer) has its own memory and possibly hard drive (disk).  The memory within a node is known as "shared memory" because each core
MPI stands for message passing interface and is what allows parallelization across nodes.
<a name="changes"/>
## Proposed changes
[Return to top](#Top)

A series of big, behind-the-scenes changes are needed in order to make Psi4 MPIcompatible.  

<a name="printer"/>
## Printer Object
[Return to top](#Top)

<a name="worldcomm"/>
## WorldComm Object
[Return to top](#Top)

<a name="MPI"/>
## What an MPI developer needs to know
[Return to top](#Top)

<a name="noMPI"/>
## What an non-MPI developer needs to know
[Return to top](#Top)