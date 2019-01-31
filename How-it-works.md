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

![](http://latex2png.com/output//latex_475a99a48241fa1f703cb479ee4d9d9c.png)  

And the M matrix (the eigenvectors) defines our transformation from the adiabatic to the GMH diabatic representations:

![](http://latex2png.com/output//latex_53747e88baf1b22424d6627e8fb54379.png)