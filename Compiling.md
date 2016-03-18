# Compiling
Be aware that you must compile with 64 bit compiler. The memory requirements of the code are large for large systems and easily exceed the 2gb max for 32 bit compilers. I have found that compiling with cygwin on windows works.  

To compile 

    cd MAIN2/
    make 

This should generate a run.exe file if in windows or a run executable file in unix/linux. 

# Running
To run a simulation you can simply type

Linux/Unix

    ./run

Windows

    ./run.exe