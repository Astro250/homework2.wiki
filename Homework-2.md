Please submit the following homework assignment by creating a directory in the homework2 repo titled 'yourlastname_hw2'. Be careful with your add and commits, make sure you are just pushing changes made to your own directory!

**Homework 2:**

Take the code jacobi.f90 (from /project/projectdirs/astro250/class/code/hybrid cp this over to your home directory and compile it with the command "make") or write one of your own which is a hybrid MPI and OpenMP code. A very simple example would be something which does a numerical integration. For example you could modify the following MPI code to have an OpenMP part in the function integral:

https://www.dartmouth.edu/~rc/classes/intro_mpi/Numerical_integration_example.html

Here you need to remember to set up a pragma on the loop and do the reduce instruction (perhaps with some private variable) to make that work. Google around and find something to play with... 

You can even have it do something completely silly like add, exponentiate and multiply a bunch of numbers. 

Whatever you do the code should run for approximately 5 minutes when running on 2 cores - you'll probably have to modify jacobi.f90 to do more steps. I do not care that you are doing something useful or sensible - if you are doing an integral just make your dx *really* small so you can see the cost benefit from below.

****However, I do care that you get the same result (to within machine precision) regardless of how it is run below and this needs to be printed out.***

For now, lets compile on the cori login nodes and just submit to the haswel partition of the machine. KNL's will come next week (and how to optimize for either/both).

Create a submit script so that the standard out gets saved to either the job file or a file you name. 
Then, to start, I would like you to run it straight up in MPI on 2 nodes using all the cores you have available. You should have your srun command prefixed with time so we can see the output. 

Then I would like you to try 6 more example runs, all in the same submit script, with different MPI tasks and OpenMP threads so that we can see the difference. Thus you should change OMP_NUM_THREADS and the srun commands each time. Do whatever you want but I want the extremes covered which is the above, pure MPI on everything, to just 2 MPI tasks with the rest being fully OpenMP on each node. You can certainly play with the hyperthreads as well.

You'll need to push your code, any compile options and the submit script to the git repo.

The homework will be due Friday March 3.