# ConnectedSTL: How it works

## Basics

`ConnectedSTL` is for dealing with STL files.  To load an STL file into a new `ConnectedSTL`, call `fromBufferGeometry`.  The input `THREE.BufferGeometry` is unmodified.

`ConnectedSTL` stores 3 main structures:
* `positions`: An array of floating point.  Every 3 is an XYZ coordinate.  Every 9 is a face.
* `neighbors`: An array of neighbors, one for each edge.  The length is `positions.length/3`.  Each element corresponds to an XYZ coordinate in positions.  For example, `neighbors[0]` is the neighbor of the edge from positions[0..2] to positions[3..5].  The values stored are between 0 and `neighbors.length-1`.  `null` means the edge has no neighbor (or it's unknown).
* reverseIslands: An array of integers, one for each face.  The length of the array is thus `positions.length/9`.  If two faces have the same reverseIslands value, that means that they are part of the same shape.  There can be multiple disjoint shapes in a single ConnectedSTL, even though the STL standard doesn't support this.  `null` means that the island is not part of any shape and is tagged for deletion.

### Floating point issues

There are many issues with floating point in STL.  For example, two values that aren't the same at float64 (javascript native variables) might become the same when written as float32, which is the binary format for STL files.  For this reason, there is a rounding function that will round all values to 32-bit floats.

After rounding, some triangles might have a normal of 0 because either there are two identical vertices or there is a 180 degrees angle in the triangle.  Triangles with normal=0 are harder to find neighbors because we can use the normal to give us a hint about how to connect them.

## Major functions

### `findNeighbors()`

Basically copied from isolatedGeometries.  The explanation of how it works is [here](https://github.com/kennethjiang/OctoPrint-Slicer/issues/133).  When `fromBufferGeometry` is called to read in a new `THREE.BufferGeometry`, this is called to complete the `neighbors` array.  To then extract them as separate bufferGeometries, use `isolatedBufferGeometries()`

### `splitFaces(plane)`

This function goes through all the faces and splits them so that each face is entirely in one side of the plane or the other, with no faces crossing the plane.  For example, if we start with a black triangle with a red plane going through it:



## Helper Functions

`clone()`: Clone this `ConnectedSTL`.

`range(x)`: Returns an iterable from 0 to x-1.

`fromBufferGeometry(bufferGeometry): Loads the input `THREE.BufferGeometry` into `this`.

`keyForTrio(position)`: Helper function to make a hash key of an XYZ trio at position..position+2.

`vertexPositionMap()`: Make a `Map` from XYZ coordinate to position in `positions`.

