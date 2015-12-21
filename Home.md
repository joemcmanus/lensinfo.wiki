This is a python script that reads lens info out of EXIF data to create graphs of the camera, lenses and focal length used.

Usage is:

lensinfo.py fileName - which just displays exif info from a single file

lensinfo.py directoryName - reads all files in directory recursively and create a graph.

Requires matplotlib, scipy & exifread.

Scipy : http://www.scipy.org/install.html
Exifread: https://pypi.python.org/pypi/ExifRead
Matplotlib: http://matplotlib.org/
Example usage and output:

lensinfo.py vacationPics
![](https://lh3.googleusercontent.com/-vVvPaGukrCo/VU2TyUUjphI/AAAAAAAAV7Q/e4v1iJu3D_E/s800/lenses2015.png)
