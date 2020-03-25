# File metadata

> **Note:** The contents on this page was determined through trial-and-error as currently official documentation on this topic seems to be sparse.

## Translating coordinates to sequence index

Specific images in the ND2 file are referred to using their _sequence index_, which is an unsigned integer.


## Experiment metadata

The experiment metadata describes the **number and order of the images**. The file experiment structure contains the following fields:

* ``count`` - Number of images
* ``nestingLevel`` - Level of the loop (order of coordinates)
* ``parameters`` - Parameters of the loop (structure)
* ``type`` - Type of acquisition

The following are known types:

|  Type         |  Description            |
|---------------|-------------------------|
|  'TimeLoop'   |  Time loop acquisition  |
|  'XYPosLoop'  |  Multi-XY points        |
|  'ZStackLoop' |  Z-stack                |
|  'NETimeLoop' |  Unknown                |

## Example

File has 19 timepoints and 35 XY locations.

|  count  |  nestingLevel  |  type         |
|---------|----------------|---------------|
|  19     |   0            |  'TimeLoop'   |
|  35     |   1            |  'XYPosLoop'  |



On a file with the following metadata nesting orders:
```
TimeLoop - 0
XYPos - 1
```
coordinates of [10, 0] gives XY = 1, and T = 11;












