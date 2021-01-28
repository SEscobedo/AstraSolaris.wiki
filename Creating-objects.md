# Creating objects

Astra Solaris generates most of objects in a procedural way, getting data from a database file that contains all the information needed to produce the object. The objective is to allow collaborators to add astronomical objects without changing a line of code. Adding a new register in the database will add automatically the object to the model.

## Planets
Planets are generated from the table in the file planets_run.csv

Adding a new row in this table will add a new planet in the model.
The columns of the table are:

* Name
* Realtive_Equatorial_Radius
* Relative_Polar_radius
* Mass
* Orbit_semimajor_axis_[UA]
* Inclination
* L_ascending_node
* Mean_Longitude
* Obliquity
* Sideral_rotation_period
* Right_ascention
* Declination
* Reference_Date
* Model
* ModelScale
* Mesh_[dataset]
* TextureFile
* NormalMap
* BumpMap
* BumpScale
* AOMap


