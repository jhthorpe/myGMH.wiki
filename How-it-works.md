Here's how formation of GMH diabats works. Say we have two adiabatic states, 1 and 2. These states are, say, pre and post charge transfer, but they are really a combination of the wavefunction of both molecules. We can write the _adiabatic_ Hamiltonian in the form of a rank-2 matrix:  
  
![](http://latex2png.com/output//latex_f3df7671dfc16fbcc7f17fd0c99ff9e6.png)  

However, the charge transfer problem is more easily dealt with a diabatic form, where the charge is initially localized on one site (a), and then transfers to a different site (b). This produces the diabatic Hamiltonian:  

![](http://latex2png.com/output//latex_ae42c69a0d870fd90eda8566bd3b4414.png)  

Where the off-diagonal terms are the electronic coupling terms. Clearly, diagonalizing the diabatic Hamiltonian is some sort of transformation of the adiabatic one. The question then becomes: "how do we transform the adiabatic to the diabatic"?

Enter the Generalized Mulliken-Hush approach. It is remarkably simple, yet powerful, and claims that the proper diabats are defined as having no transition dipole moment between them. This amounts to diagonalizing the adiabatic dipole moment matrix:

![](http://latex2png.com/output//latex_117bd7c2190d95ca4e149ba83565bfc1.png)  

to the diabatic form:  

![](http://latex2png.com/output//latex_1021115e1a7c3a855a0349b9c6452590.png)  

Where it is clear that the off-diagonal elements between diabats (u_ab) are zero. Clearly this is just the eigenvalue problem:

![](http://latex2png.com/output//latex_3e4d0f2e208e18749a26df5b1005ee6d.png)  

And the M matrix (the eigenvectors) defines our transformation from the adiabatic to the GMH diabatic representations:

![](http://latex2png.com/output//latex_76e5956819f05ba0b89ede434ce889ff.png)  

The power of the GMH approach is that we are not limited to only two-level systems. Take, for instance, the following situation. We have a molecular system with two sites (somewhat separated molecules): X,Y. In the diabatic picture, the charge is on "molecule" (diabat) X. It then undergoes electron transfers of the following varieties:
      
      X(2s) + Y -> X + Y(2s)  
      X(2s) + Y -> X + Y(2Px)  

Where the end products Y(2s) and Y(2Px) are localized on the same "site". The diabatic Hamiltonian we are seeking is then...

![](http://latex2png.com/output//latex_0068216218932b08dea19aa11bf0a066.png)

Where the the X -> Y transfers are diabatic, but the states with charges localized on Y (2S and 2Px) are locally-adiabatic. The procedure is then as follows:

1. Fully diagonalize adiabatic dipole matrix. 
2. Use this transformation matrix to obtain the fully-diabatic Hamiltonian. 
3. Transform the fully-diabatic Hamiltonian into the desired GMH Hamiltonian. 
4. Use this transformation matrix to transform the (currently diagonal) dipole matrix into the GMH dipole matrix.

This, obviously, requires a specialized routine for step 3, which is located in the hcbd.f90 module here. This module uses a hand-coded Jacobi-Rotation scheme to eliminate the required elements to within numerical precision. 

Additionally, one should be very careful that your diagonalizer does NOT change the positions of the eigenvalues/eigenvectors (my hand-coded one does not).

 It should be noted that the dipole matrix is a 2-dimensional matrix, where each element is the scalar-projection of that cartesian dipole vector onto the average dipole differences vector (between diagonal elements). 