The following is the designed usage of vertical coordinate:
```c++
CartesianDomain domain(HYBRID_PRESSURE_SIGMA);
CartesianMesh mesh(domain);

domain.setAxis(0, "x", "x axis", "m", 0, PERIODIC, 1, PERIODIC);
domain.setAxis(1, "y", "y axis", "m", 0, PERIODIC, 1, PERIODIC);
domain.setAxis(2, "eta", "eta axis", "1", 0, RIGRID, 1, RIGRID); // This line could be skipped.
domain.vertCoord().init(A, B); // The size of A and B should be consistent with the vertical dimension size of the mesh.

mesh.init(10, 10, 10);
```
The topographic elevation can be created as:
```c++
CartesianField<double> topo;

topo.create("topo", "m", "topographic elevation", mesh, CENTER, 2); // It is two dimensional.
```
TODO list
---------
- Choose a generic form of terrain following coordinate.