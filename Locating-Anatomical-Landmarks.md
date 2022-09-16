Anatomical landmarks are required to be identified for each CT scan prior to the deformation. The landmark voxel location is entered into the [json info file](https://github.sydney.edu.au/ACRF-Image-X-Institute/CTHeadDeformation/wiki/Json-File-Format). 
The location of vertebrae in a CT scan is shown in the figure below:

![Vertebrae locations in different Sagittal slices of a CT scan ](https://github.sydney.edu.au/ACRF-Image-X-Institute/CTHeadDeformation/blob/master/docs/VertebraeLocations.png)

The Voxel for the intervertebral joint in the superior-inferior direction is the mid-point between vertebrae. For example, the superior-inferior voxel for the C1-C2 joint is the midpoint of the gap between the C1 and C2 vertebrae. 

The voxels for the intervertebral joints in the anterior/posterior and left/right directions is the centre of the vertebrael body. An example of the centre point is shown in the image below. The red circle represents the outline of the vertebral body, and the blue circle shows the approximate centre of the vertebral body.   

![Centre of the vertebrae](https://github.sydney.edu.au/ACRF-Image-X-Institute/CTHeadDeformation/blob/master/docs/Centre-Vertebrae.png)
