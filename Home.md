Linear static problems
========
The linear elasticity application solves the partial differential equation,

![image](http://mathurl.com/hhp8e6x.png)

which represents the point-wise equilibrium equation and boundary conditions, with the material law

![image](http://mathurl.com/h3ld5uu.png)

and kinematic relation

![image](http://mathurl.com/gqnc2zm.png)
- ![image](http://mathurl.com/guktmek.png) is the stress tensor field
- ![image](http://mathurl.com/zfjkzl8.png) is the displacement vector field
- ![image](http://mathurl.com/jm2mtk5.png) is the body load vector field
- ![image](http://mathurl.com/glf9esg.png) is the linear material tensor
- ![image](http://mathurl.com/hq4xc9j.png) denotes the strain-giving differential operator
- ![image](http://mathurl.com/jqsh6l2.png) is a prescribed displacement function on the boundary ![image](http://mathurl.com/h2vh6ex.png)
- ![image](http://mathurl.com/hkuqonb.png) is a prescribed traction function on the boundary ![image](http://mathurl.com/h9gn8gu.png)
- ![image](http://mathurl.com/jqql6h4.png) is the unit outward-directed normal vector on the boundary ![image](http://mathurl.com/h9gn8gu.png)

The integral form of the above equations, which forms the basis of the finite element implementation, reads

![image](http://mathurl.com/gveovu5.png)

for any virtual strain ![image](http://mathurl.com/gp6xojt.png) and associated virtual displacement field ![image](http://mathurl.com/z7jon7l.png) of the appropriate space of test functions satisfying the homogeneous Dirichlet boundary conditions ![image](http://mathurl.com/j22ugqo.png).

Free vibration analysis
-------------------
The linear elasticity application can also solve the free vibration eigenvalue problem. The displacement field is then assumed to exhibit simple harmonic motion in time

![image](http://mathurl.com/zhj3zue.png)

The integral form of the dynamic equilibrium equation, with the absence of external loads, then reads

![image](http://mathurl.com/jcwzo4a.png)

</center>
where \(\rho\) is the mass density of the material. When inserting the spatial discretization for the unknown function \(\mathbf{u}(\mathbf{x})\) as well as the consititutive and kinematic relations defined above, this transforms into the eigenvalue problem

<center>
\(\delta\mathbf{v}^T(\mathbf{K} - \omega^2\mathbf{M})\mathbf{v} = 0\)

</center>
where \(\mathbf{K}\) and \(\mathbf{M}\) are respectively the assembled stiffness matrix and mass matrix. This equation can be solved for the angular eigenfrequencies (\(\omega\)) and associated eigenvectors (\(\mathbf{v}\)) by the eigenvalue solver, using [mode](/IFEM_settings_eigen_solver#<mode> "wikilink")=4.