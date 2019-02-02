To use this program, you need three files:

1. gmh.data          => contains information about the coupling between states
2. dipole.data       => contains information about dipole moments
3. adiabat.data      => contains information about adiabatic energies

The structure is as follows:

**gmh.data**  
  
      3        #number of adiabatic states
             
      1         
      1  1   
      1  0  1    #lower diagonal coupling matrix. 1 : diabatically coupled, 0 : not.  

**dipole.data**  
     
      10         #x component dipole data
      2 1        #element (2,2) is the x component of the 2nd adiabatic dipole moment
      1 5 10     #element (2,1) is the x component of the 1 -> 2 transition dipole moment

      10         #y component dipole data
      2 1
      1 5 6

      10         #z component dipole data
      2 1
      1 25 -5  

**adiabat.data** 
    
      -10        #energies (relative or otherwise) of adiabatic states
      -20
      -15 
  

**Running a calculation**  
Just call the 'gmh' program that was compiled in 'bindir' (in the Makefile). 

    
      