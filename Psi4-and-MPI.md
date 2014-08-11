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
[Return to top](#Top)

Before we get to the title question let us define some terminology (for the computer nerds out there, yes, I realize what I am saying is a simplification).  A typical supercomputer can be thought of as a series of computers that have been networked together.  Each computer is typically termed a node, and each processor, within a node is termed a core.  Each node has its own memory and possibly hard drive (disk).  The memory within a node is known as "shared memory" because each core within the node shares it.  On the scale of the supercomputer, however, all of the memory together is known as "distributed memory" because it is distributed among the nodes.

It is very important to understand the previous two sentences before moving on.  Under a distributed memory model each core can only directly access a small part of the total memory available on the supercomputer, specifically the memory that is on its same node.  All other parts of the supercomputers memory can be accessed by a particular core, but it must be done indirectly.  In general the overwhelming majority of the memory available for a particular program, is only available to each core indirectly.  

Unfortunately indirect, or more commonly termed "remote", access of memory is costly in terms of time because the data needs to be sent via "slow" cables among the nodes.  On the other hand, the shared memory available to a core can be accessed very quickly.  What this amounts to is programs need to take into account where stored data lives and try to minimize accessing memory outside of the node.  Consequentially, it is essential that the programmer can micromanage these operations and that the resulting programs store data in logical layouts.

MPI stands for message passing interface and is the most common way of micromanaging the previously described memory situation.  Under MPI, tasks (a generalization of nodes and cores, that for the time being can just be thought of as equivalent to nodes) pass messages among themselves.  These messages are the remote data.  Say I have a 10-dimensional vector and each element "x" of that vector is stored on node "x" then, if say node 2 needs element 3, node 3 sends element 3 to node 2 as a message.  Passing is required because node 2's memory is distinct from that of node 3 (we are operating under a distributed memory situation).  In practice one will not store one element of a vector per node, but rather blocks of the vector will be on each node.  MPI then moves around blocks of the vector, not elements. Because in C++ essentially every pointer can be viewed as a vector, hopefully the generalization to other types of data is clear.  

MPI provides numerous routines to pass these messages among nodes.  At the most primitive level are what are called "Send" and "Receives".  These are messages that are between two MPI tasks; one task sends the message the other receives it.  Send and receives can then be combined into more complex algorithms, suitable for more complicated data movement.  Without going into too much more detail, there are numerous other common scenarios that occur, such as all tasks wanting to know element 3; this is called a broadcast and MPI also provides routines for it.  You can also imagine that each task has computed part of some very large summation and we want to sum the these intermediate results to get one final answer; this is known as a reduce (or all reduce) and again MPI provides a method to do it.  In general, nearly any movement of data that is needed has a corresponding MPI routine, and those routines are to be preferred as they are highly optimized.

In order to understand what needs to be done to Psi4 for it to run under MPI it is important that one has an elementary understanding of how MPI actually works.  Because Psi4 currently has OpenMP parallelization we start with how that works first.  Under OpenMP parallelization a single executable is started at runtime; it then proceeds through the code until it hits an OpenMP directive.  At this point the code becomes parallel and remains parallel until the directive ends.  When the directive ends we have a serial environment again.  Thus parallel "gotchas" need only be considered in the parallel regions.  An MPI run of say "n" MPI tasks works by
starting "n" separate executions of the program.  Each one of these executions then runs through the source code until it hits an MPI directive telling that task to either do something or not do something.  After the MPI directive, the code is still parallel.  Thus the important distinction is that the parallel "gotchas" are not mitigated to parallel regions, but instead need to be accounted for throughout the entire code.

Finally, it is worth briefly touching on MPI's relationship to OpenMP.  OpenMP only works for shared memory, whereas MPI technically works for both shared and distributed memory.  However, because OpenMP's syntax is so much simpler than MPI's it is not uncommon to use OpenMP to manage shared memory parallelization and MPI to manage the distributed parallelization; this is known as MPI/OpenMP hybrid parallelization.  Again there is no reason why MPI can't handle the shared memory as well as the distributed memory other than ease of syntax.  On the other hand, OpenMP can **not** manage distributed memory at all and MPI is required.  Routines that are currently written with only OpenMP parallelization can often times benefit from MPI parallelization simply by batching the routine and letting each MPI task run a batch.

<a name="changes"/>
## Proposed changes
[Return to top](#Top)

A series of big, behind-the-scenes changes are needed in order to make Psi4 MPI compatible.  First and foremost we need to implement an entire overhaul of how files are handled.  Currently there are no restrictions on which MPI task reads/or writes files (including the output file).  This means each MPI task reads and writes each file.  If we have two MPI tasks running on a node (I know I told you task==node, but in reality a task may actually be half a node, or really any combination of cores) this raises problems in that the two tasks are now competing to read and write the same data file.  If while task 1 is writing the file, task 2 starts trying to write the file, the file will be garbled.  Conversely if task 1 is trying to read the file and task 2 is writing it as task 1 reads it, task 1 will get incomplete information.  Of course there is also the possibility that the two tasks are sufficiently out of synch that task 1 writes the file, then task 2 writes the file and the only harm done is that the file is written twice; however, such behavior should never be assumed.

Some attempts in Psi4 to do just this existed already.  Numerous libraries (libmints and libpsio in particular did a good job) were careful to make sure only task 0 (in true C style, MPI numbers tasks starting with 0 and as a result task 0 is often thought of as the master task, although there really is nothing intrinsically special about it other than we are always guaranteed to have a task 0) edited files.  In principle, this behavior should be contained within an object so that each developer who reads and writes files should only have to use this object for file manipulations and the object will guarantee everything is done "on the up and up".  Psi4 also provides the (slightly hidden) option to print output directly to the screen.  Although not a file per se, such printing still suffers from the possibility of each message possibly being printed multiple times.  Because within C++ stdout and files are polymorphically related, both of these problems can be handled by the same solution.

The second large change is implementing a class that will handle all of the MPI calls.  In particular such a class is important because it allows for nested MPI parallelism.  One problem with the way MPI was originally being brought into Psi4 was that it did not allow for multiple communicators (a technical aspect described below in [What an MPI developer needs to know](#MPI))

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