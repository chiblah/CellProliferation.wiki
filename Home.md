# Introduction
Welcome to the CellProliferation wiki!


1. Introduction to the package and what can be done with it.


# Classes
## 1. Main 
Deals with the user interface, parsing of input parameters and run time exceptions thrown by other classes.

**Variables**
* String ORGANISM (Human or Mouse)
* int SEX (0 or 1 i.e F or M)
* int INITIAL_POPULATION_SIZE
* int SIM_DURATION
* int TIME_INTERVAL

_**Begin Main**_
* Parse command line arguments
* For each set of arguments, create a Simulation object and pass values to its constructor new

_**End Main**_

### 2. Simulation
The simulation object receives parameters from the main class and acts as the simulation executive for each instance of a simulation, storing data to be passed to a corresponding DataAnalysis object.


**Instance variables**
* String ORGANISM
* int SEX (0 or 1 i.e F or M)
* int INITIAL_POPULATION_SIZE
* int SIM_DURATION
* int TIME_INTERVAL
* int current_timepoint = 0
* int newest_gen = 0
* int id_of_last_created_cell

_**Begin Simulation**_
* Read header line from Genome_data.txt file; this will be different depending on the organism and sex values of the Simulation object
* Initiate instance variables, including the values received from the Main method.
* Initiate a new unlabelled population of size INITIAL_POPULATION_SIZE; id_of_last_created_cell = the id of the last cell in the initial population
* While(current_timepoint =< SIM_DURATION)
* Progress through time at TIME_INTERVAL intervals
* For each cell
* If cell can_divide
* Generate number between 0 and 1
* Set daughter_cell_one to current cell
* Create a new Cell object with a blank genome
* Set daughter_cell_two to the newly created Cell object
* Create two temp_genome data structures
* For each chromosome
* Generate number between 0 and 1
* If number >= 0.5
* temp_genome_one outcome = A
* temp_genome_two outcome = B
* else
* temp_genome_one outcome = B
* temp_genome_two outcome = A
* Write temp_genome_one to daughter_cell_one, temp_genome_two to daughter_cell_two

     	Key
	OS - Strand original state
	NS - Strand new state, labelled

* Construct a corresponding DataAnalysis() object

_**End Simulation**_

### 3. Cell
The cell object stores variables for the various properties of each cell and also contains instance methods to gain access to and change the values of these variables.

**Instance variables**
* int 		cell_id
* int 		cell_gen 
* boolean 	can_divide 
* int[][][]	genome

**Instance methods**
* GetGen()
* SetGen(int new_gen)
* GetCanDivide()
* SetCanDivide(boolean new_status)
* GetGenome()
* SetGenome(int[][][] new_genome)
* toString() - Returns a string representation of the values of instance variables including a concise representation of the genome’s label status.

### 4. DataAnalysis
This object deals with data received from a simulation object and deals with generating the necessary output after performing calculations to obtain fractional DNA synthesis on single cells and bulk populations. There is a one to one relationship between this object and a simulation object

**Instance variables**
* int 		diploid_genome_size
* String[] 	genome_data
* int 

_**Begin DataAnalysis**_
* Import genome data from Genome_data.txt file
* diploid_genome_size = sum of all chromosome sizes from a diploid genome, this accounts for size differences between XX and XY genotypes

_**End DataAnalysis**_
