# Generated Files

## Data*X.txt Data*Y.txt Data*Z.txt Files

These files are generated during the course of the simulation. Every so many time steps information collected during the simulation is output to these files. The columns of these files are listed as follows:

* Column 1 Time [s]
* Column 2 Current [A]
* Column 3 Number of Charges on source electrode
* Column 4 Number of Charges that have reached the end electrode
* Column 5 Number of Charges within the system
* Column 6 Average charge velocity [m/s]
* Column 7 Average charge mobility [cm^2/Vs]

The *X.txt file contains all the information for charges as they move in the X direction. This means everything in the *X.txt file from column 3,4 will be related to a the electrodes at x=0 (source) and x=len (end electrode, or drain). Columns 2, 6, 7 are related to the X direction. The *Y.txt and *Z.txt files contain similar information but related to their respective directions. 