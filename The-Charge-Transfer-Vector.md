# Definition of the charge transfer vector
This is an unfortunately tricky, but important problem for the GMH scheme. The charge transfer vector defines the direction of the transition between the two diabats. It must be treated differently for each of the three following cases. However, within reason, the results should not be too sensitive to the choices below. 

## Two States, Two Sites
  This is simply a 2x2 matrix. There are two possible systems, symmetric and asymmetric, in reference to the energy of the diabats and dipole moments.  

### The Asymmetric Case  
  For an example, think about (He--H)+. Here, the charge transfer vector is defined as the difference between the dipole vectors of the initial and final adiabatic states. 

### The Symmetric Case  
  For an example, think about (He--He)+. The dipole moment of this system does not change between the initial and final adiabatic states, and so we use the transition dipole moment as the charge transfer vector. 

## Multiple States, Two Sites  
  This is a little bit more complicated. Fortunately, we are still only dealing with two sites in the diabats. In this case, we take the average of either the dipole differences or the transition dipole moments as the definition of the charge transfer vector. 

### The Asymmetric Case
  Average the differences between the adiabatic states' dipole moments. 

### The Symmetric Case
  Again, all differences in dipole moments between adiabats are zero. In this case, the average of the transition dipole moments is used.

## Multiple States, Multiple Sites  
  This can be treated in a pair-wise fashion, provided states on individual sites are not too strongly mixed (I do not fully understand this, it was communicated to me by Bob Cave). 

  