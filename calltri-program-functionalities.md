calltri is a C++ program which accesses the triangle library and outputs a list of vertices of the created trianglular mesh.
It consists of the following main functions 

**1. input_polygon_vertices** 

Function argument: (std::vector< std::vector<REAL> > PolygonVertices)

Return type: void

Enter the polygon vertices. This is a mandatory function.

Note: REAL could be float or double depnding on the preprocessor declaration in calltri.h file 
The relavant code snippet(in calltri.h) is as follows
```
/* If SINGLE is defined when triangle.o is compiled, it should also be       */
/*   defined here.  If not, it should not be defined here.                   */

/* #define SINGLE */
#ifdef SINGLE
#define REAL float
#else /* not SINGLE */
#define REAL double
#endif /* not SINGLE */

```

**2. input_holes** 

Function argument: (std::vector< std::vector< std::vector<REAL> > > InputHoles, std::vector< std::vector<REAL> > InternalHolePoint)

Return type: void 

Enter the hole vertices and an internal point within the hole.  This is a mandatory function if there is any hole within the polygon.

**3. basic_triangulation**

Function argument: (bool DEBUG)

Return Type: void

This function makes a function call to another function namely triangulate(in the triangle library). The code snippet is as follows.
```
  /*   Triangulate the points.  Switches are chosen to read and write a  */
  /*   PSLG (p), preserve the edges of convex hull (c), number everything from  */
  /*   zero (z) and produce an edge list of triangulation (e), a Voronoi diagram (v) */
  /*   a triangle neighbor list(a list of triangles neighbouring each triangle) (n) */
  /*   and supress all explanation of what Triangle is doing, unless an error occurs (Q) */

  triangulate("pczevnBQ", &in, &mid, &vorout); /* add -B switch if you are not considering pointmarkerlist */

```
The first argument of triangulate is a set of character [switches](https://www.cs.cmu.edu/~quake/triangle.switch.html). Use it as per your requirement. 

**4. refined_triangulation**

Function argument: (bool DEBUG)

Return Type: void 

This function makes a function call to another function namely triangulate(in the triangle library). The code snippet is as follows.
```
  /* Refine the triangulation according to the attached */ 
  /* triangle area constraints.                         */

  triangulate("pqrzBPQ", &mid, &out, nullptr);  /* Add -a switch if you are considering trianglearealist */
```
The first argument of triangulate is a set of character [switches](https://www.cs.cmu.edu/~quake/triangle.switch.html). Use it as per requirement. 


**All the below mentioned functions have optional usage**

**5. input_pointattributelist**

Function argument: (int NumberofPointAttributes, std::vector<REAL> PointAttributeList)

Return Type: void

NumberofPointAttributes: Number of attributes you wish to assign to each node.

PointAttributeList: It is an array of pointattributes. Attribues are the physical quantities associated with nodes of a mesh like mass, conductivity etc.

**6. input_pointmarkerlist**

Function argument: (std::vector<int> PointMarkerList)

Return Type: void

It is an array of point markers. 

**7. input_regionlist**

Function argument: (int NumberofRegions, std::vector<REAL> RegionList )

Return Type: void

An array of regional attributes and area constraints. The first constraint's x and y coordinates are at indices [0] and [1], followed by the regional attribute at index [2], followed by the maximum area at index [3], followed by the remaining area constraints. Four REALs per area constraint.  Note that each regional attribute is used only if you select the 'A' switch, and each area constraint is used only if you select the 'a' switch. 

**8. tri_areaconstraintlist**

Function argument: (std::vector<REAL> TriangleAreaList)

Return Type: void

An array of triangle area constraints. One constraint per triangle. 

**9. GetInstance**

Return Type: struct triangulateio i.e All the members of the struct triangulateio(defined in triangle.h file in the triangle) instance of the created mesh.

Refer to the [triangle library](https://www.cs.cmu.edu/~quake/triangle.html) for more information. You will also have to include the above mentioned optional functions in wrap_call_triangle if you wish to access them.