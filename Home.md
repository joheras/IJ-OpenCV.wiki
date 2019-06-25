# Introduction
IJ-OpenCV provides a set of converter functions between OpenCV and ImageJ objects (Images, ROI...).  
This allows to easily apply OpenCV functions on images opened in Fiji, by first converting them to an OpenCV matrix.  
Have a look at the [javadoc](https://joheras.github.io/IJ-OpenCV/) of IJ-OpenCV for the list of classes.

# Documentation
Most (if not all) OpenCV functions are available for Java (and associated scripting languages). 
Refer to the [OpenCV API](https://jar-download.com/artifacts/org.bytedeco.javacpp-presets/opencv/3.4.2-1.4.2/documentation) for the details.

__NB__: Make sure to use objects, functions from `org.bytedeco.javacpp` and not `org.opencv.core` which have different attributes and functions definitions which were not functional with IJ-OpenCV/Fiji.

Similarly there is some apparent redudancy for the function in the javacpp API.

ex : Transform exists in 3 different places :
* <code>org.opencv.core.Core.transform</code>
This one takes <code>org.opencv.core.Mat</code> as input. It is currently challenging to have such object in Fiji.

* <code>org.bytedeco.javacpp.opencv_core.cvTransform</code>
using <code>CvArr</code> as input, but even if you manage to convert your input as a <code>CvArr</code> it crashes Fiji. Apparently it is a deprecated version.

* <code>org.bytedeco.javacpp.opencv_core.transform</code>
That's the one to use ! It takes only <code>org.bytedeco.javacpp.opencv_core.Mat</code> as input, which is the most approriate in Fiji/Jython
# Matrices
The first thing to know about OpenCV is that most functions works with images as matrix object, while ImageJ uses ImagePlus or ImageProcessor object.    
For this purpose, IJ-OpenCV provides some converters :
```python
# Jython snippet for Image conversion between ImageJ and OpenCV (using Fiji script interpreter)
#@ ImagePlus ImP 
from ijopencv.ij      import ImagePlusMatConverter
from ijopencv.opencv  import MatImagePlusConverter
from ij               import ImagePlus

# Convert ImagePlus (actually the contained ImageProcessor) to Matrix object
imp2mat = ImagePlusMatConverter()
ImMat = imp2mat.toMat(imp.getProcessor())
print ImMat

# Convert Matrix object to ImageProcessor
mat2ip = MatImagePlusConverter()
NewIP  = mat2ip.toImageProcessor(ImMat)
NewImp = ImagePlus("Matrix converted back to ImagePlus", NewIP)
print NewImP
```

Such kind of converter is also available for PointRoi to opencv keypoints...

## Typical matrices
```python
from org.bytedeco.javacpp.opencv_core	import Mat, CvMat, vconcat

# Identity Matrix of size (3x3) and type 8-bit
Id = Mat().eye(3,3,0).asMat()
print Id
print CvMat(Id) # handy to visualise the matrix

# Matrix of ones (3x3) 
One = Mat().ones(3,3,0).asMat()

# Matrix of zeros (3x3) 
Zero = Mat().zeros(3,3,0).asMat()

# Custom Matrices
# 1D-Matrix can be initialize from a list
# For 2D (or more) we have to concatenate 1D-Matrices

Row1 = Mat([1,2,3,4,5]) # 1D matrix 
Row2 = Mat([6,7,8,9,10])

TwoColumn = Mat()              # initialise output
vconcat(Col1, Col2, TwoColumn) # output stored in TwoColumn
print CvMat(TwoColumn)
```
Again use the `org.bytedeco.javacpp.opencv_core.Mat` and not the `org.opencv.core.Mat`. 

# Scalar
In addition to Matrices, opencv allows to use Scalar objects.  
A scalar is a 4 item element (v0, v1, v2, v3).  
If v1=v2=v3=0 then the Scalar is real.  

```python
from org.bytedeco.javacpp.opencv_core	import Scalar

# Real scalar can be initiated with a float parameters
Number = Scalar(5.0)
Number = Scalar(float(5))
print Number

# Using an integer as parameter has a different meaning
Empty = Scalar(5) # This initiate an empty Scalar object of size 5
print Empty

# Alternatively one can set the other values of the Scalar
Complex = Scalar(1,2,3,4)
print Complex
```

# Operations
It is possible to perform some operations between matrices, or between Scalar and matrices.

``` python
from org.bytedeco.javacpp.opencv_core	import Scalar, Mat, subtract

A = Mat([1,2,3,4,5])
B = Mat([1,2,-3,-4,0])

Number = Scalar(10.0)

## Number - B ( B-Number is also possible)
Expr = subtract(Number,B)
print CvMat(Expr.asMat())

## A - B
Out = Mat() 
subtract(A,B,Out)
print CvMat(Out)
```