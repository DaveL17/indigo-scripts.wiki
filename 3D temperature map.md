## 3D Temperature Map Scripts

There are two scripts (sample images are at the bottom of this page:
1. [3d_map.py](https://github.com/DaveL17/indigo-scripts/blob/master/3D_map.py) 
  where rooms are represented by cubic rectangles, allowing a more
  3 dimensional view of the home.
1. [3d_map_planar.py](https://github.com/DaveL17/indigo-scripts/blob/master/3D_map_planar.py) 
  where rooms are represented by flat rectangles, allowing each level to be 
  more easily distinguished from others.
   
In order to adapt either script to an Indigo environment will require a bit 
of revision.

#### Important
The script requires a few additional libraries to work. The script requires 
Python 3 and some form of graphic back-end (I use ffmpeg). Because Indigo 
does not presently support Python 3, it will be necessary to invoke the 
script using some other means than a typical Indigo Python script. Accomplishing
this is beyond the scope of this wiki. 

#### Providing data from Indigo to the script
This can be done in a variety of ways. I have included a reference to 
`sys.argv()`. This allows the needed data to be passed to the script via 
a command line parameter.

#### Color Map
The script is set up to use the 'bwr' color map.  This map colors the plot using 
a range of colors traversing from blue through white to red. There are *many* 
other color maps supported by Matplotlib, and a link is provided to a list of 
the standard maps. It is also possible to create custom maps; however, that is 
beyond the scope of this wiki. The range of values that designate the boundaries 
of this map are within the `Normalize(vmin=50, vmax=80)` call. Using 'bwr' as 
an example, any value of 50 or lower would be colored blue and any value of 80 
or greater would be colored red. For another category of data -- for example, 
huidity -- a map from white to blue could be used.

#### Occupancy
A sample bit of code shows one way that occupancy could be reflected within 
plotted image. This creates a point within the image at the designated 
coordinates.

#### Animation
Another sample bit of code shows how to save the image as an animated plot and 
how to save it to disk.  As mentioned above, this code requires some additional 
libraries in order to function.

#### Options
Although developed to display temperature variations, the script could easily 
be adapted to display humidity, illumination, motion, etc.

##### 3D Temperature Map
![3D Temperature Map](img/Figure_1a.png)  
##### 3D Planar Temperature Map 
![3D Temperature Map Planar](img/Figure_1b.png)  

#### Downloads
[3D Temperature Map Animation (300 Kb)](img/anim_20_600_60fps.mp4)  
[3D Temperature Map Planar Animation (3 Mb)](img/anim_24_1500_60fps_planar.mp4)
