## Input File Description 
The fluidity input file is current a simple text file, by default the program looks for a file called 'pvt.in'. However, you can name it however you want and pass it as a command line argument to the program.  The test cases included are also meant to serve as examples and you can find a number of input files for different simulations [there](https://github.com/edwardthomas/phase-equilibria-software/tree/master/PVT_calc/Test%20Cases). 

A number of keywords are available, and the list is constantly growing. The currently available keywords and their descriptions are described here. 

* `NC_NP` - The number of components in the system followed by the max number of phases
* `COMPS` - Names of the components in system, separated by spaces 
* `EOS` - Equation of state used for calculations
* `SIMULATION` - The type of simulation to run
* `TEMP` - List of temperatures, separated by spaces
* `PRES` - List of pressures, separated by spaces