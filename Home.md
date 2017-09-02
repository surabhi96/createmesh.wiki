# Welcome to the createmesh wiki!

## The Repository contains the following directories
### 1) build
Contains the necessary make files to compile our c++ programs. 
It also contains a jupyter notebook and a python program.
#### What does the Jupyter Notebook do?
Visualization of the created triangular mesh.
* Inputs: 
1. Polygon vertices[X,Y] : To be entered in counter clockwise direction starting from any vertex of the polygon. 
The vertices are entered as a list of lists.
```polygon_vertices = [ [X1,Y1], [X2,Y2], [X3,Y3], ... , [Xn,Yn] ]``` where ```[Xn,Yn]``` is the 'n'th vertex of the polygon.

2. Hole vertices[X,Y] : The vertices of a hole are to be entered in clockwise direction starting from any vertex of the hole. A hole is represented by its vertices entered as a list of lists. All the holes in the polygon are represented as a list of lists of lists.
```
hole = [ [[X11,Y11], [X12,Y12], [X13,Y13], [X14,Y14]], [[X21,Y21], [X22,Y22], [X23,Y23]], .... ] 
```
where ```[[Xn1,Yn1], [Xn2,Yn2], .., [Xnm,Ynm]]``` are the 'm' vertices of the 'n'th hole. 

3. An internal point which lies inside the hole : Enter the [X,Y] coordinates of any one point within the hole. For every hole such an input is to be given and hence all such points are stored as a list of lists. 
```internal_hole_points = [ [X1,Y1], [X2,Y2], [X3,Y3],..., [Xn,Yn] ]``` where [Xn,Yn] are the coordinates of any one point within the hole 'n';  n = 1, 2,... (number of holes)

**Note:** Set debug = 0 if you do not want to print the output of triangulation in your terminal.  

#### 2) lib
Contains the following libraries 
1. **pybind11**
2. **triangle** -> to create mesh of an input polygon.

#### 3) createmesh_files
Contains the following files 
1. **calltri**
: It is a C++ program which accesses the triangle library and outputs a list of vertices of the created trianglular mesh.

**Note:** Currently there is a provision to define the input polygon and holes(if any) by a set of vertices(as done in the Jupyter notebook). However the triangle library allows a user to define many other properties of the input polygon. See [calltri program functionalities](https://github.com/surabhi96/createmesh/wiki/calltri-program-functionalities) for more information 

2. **wrap_call_triangle**
: It is a C++ wrapper which wraps the calltri C++ program so that its(calltri) functionalities can be accessed from python.

#### 4) CMakeLists.txt

#### 5) README.md


