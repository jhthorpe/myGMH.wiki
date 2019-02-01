To use this program, you need three files:

1. gmh.data          => contains information about the coupling between states
2. dipole.data       => contains information about dipole moments
3. adiabat.data      => contains information about adiabatic energies

The structure is as follows:

**gmh.data**
      3        #number of states
             
      1         
      1  1   
      1  0  1    #lower diagonal coupling matrix. 1 means they are diabolically coupled, 0 means not.

    
      
