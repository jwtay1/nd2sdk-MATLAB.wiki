# File metadata

> **Note:** This document only details the necessary information for ND2reader to work. For full information about all the metadata available, please consult the SDK documentation.

There are three sets of metadata necessary for the ND2reader to work correctly:

  * ``attributes`` - e.g. image size, image bit depth
  * ``experiment`` - e.g. number and type of acquisitions
  * ``metadata`` - e.g. channel information including name

This data is imported into the ND2reader object when a file is opened. However, to inspect the data yourself, you can use the method ``readMetadata``:

``` matlab
attrib = readMetadata(obj, 'attributes');  %Returns metadata in a JSON string
attrib = jsondecode(attrib);  %Convert JSON to struct
```

## File attributes

The file attributes contain information necessary to initialize pointers to the picture. The attributes contains the following fields:

* ``bitsPerComponentInMemory`` - Number of bits to hold each component (channel)
* ``bitsPerComponentSignificant`` - Number of bits actually used by each component (channel)
* ``componentCount`` - Number of channels
* ``compressionLevel`` - (optional) Level of compression, if used
* ``compressionType`` - (optional) Type of compression: ``lossless`` or ``lossy``
* ``heightPx`` - Height of image in pixels
* ``pixelDataType`` - ``unsigned`` (integer) or ``float`` (double)
* ``sequenceCount`` - Number of images in the file
* ``tileHeightPx`` - (optional) Suggested tile height if saved as tiled
* ``tileWidthPx`` - (optional) Suggested tile width if saved as tiled
* ``widthBytes`` - Number of bytes from beginning of one line to the next
* ``widthPx`` - Width of image in pixels

The size of memory needed for an image is ``widthBytes`` * ``heightPx`` * ``componentCount`` * 2 (factor of 2 assuming 16-bit integers).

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


In a file with the following metadata nesting orders:
```
TimeLoop - 0
XYPos - 1
```
coordinates of [10, 0] gives XY = 1, and T = 11;

## File metadata

This metadata seems to be mostly related to microscope settings. The data is split into two main fields ``contents`` and ``channels``.

One important setting here is in ``channels/microscope/volume/axesCalibration`` which is the calibrated um/px for the image. ``channels/microscope/volume/axesInterpretation`` should have a value of ``distance`` to indicate this.

* ``contents``
  * ``channelCount`` - Number of channels across all frames
  * ``frameCount`` - Total number of images in the file
* ``channels``
  * ``channel``
    * ``name`` of the channel (set in the optical configuration in Nikon Elements)
    * ``index`` position of the channel
    * ``colorRGB`` RGB color to display the channel in
  * ``loops``
  * ``microscope`` containing microscope settings
    * ``volume`` containing information about the position
      * ``axesCalibrated`` - indicates if axes are calibrated
      * ``axesCalibration`` - 3x1 vector with calibration values
      * ``axesInterpretation`` - ``distance``: ``axesCalibration`` are in um/px
      * ``bitsPerComponentInMemory``
      * ``bitsPerComponentSignificant``
      * ``cameraTransformationMatrix`` - maps camera space to stage space
      * ``componentCount``
      * ``componentDataType`
      * ``componentMaxima``
      * ``componentMinima``
      * ``voxelCount`` - 3x1 vector indicated number of voxels

**Note from SDK manual:** The whole object as well as all the member fields are optional.
