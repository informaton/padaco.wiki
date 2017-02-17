The PAController class' callback function _menu_file_export_centroids_to_disk_callback_ controls the process of exporting the current cluster data in Padaco's memory to .csv files.  

It is activated using the GUI's menu bar.  Select _File_, _Export_, _Centroids to disk_.  A dialog will appear showing the current save path.  Choose OK or select a different path to export the centroid output to and then press OK.  

On success, a message box will appear listing the three files that were saved to disk, their location, and the option to view the path they were saved.  The files saved to disk include:

* A .csv file with cluster covariates.  The first column contains each subject ID.  Adjacent columns represent the clusters.  The values for each row represent the number of times a subject - for that row - fell into or was grouped with the cluster represented by the current column.  A value of 0 means that a subject did not have any feature vectors associated with the columns cluster.  A value of 3 means that a subject had three feature vectors (e.g. three different days of activity) which helped comprise that cluster (i.e. represented by the column).  The first row is a header column identifying each cluster.
* A .csv file showing the shape of each cluster.  The first row contains header information to describe each column.  The columns in this header row are, in order:

1. Centroid popularity (1 is highest)
2. Centroid index
3. membership count
4. Sunday (0)
5. Monday (1)
6. Tuesday (2)
7. Wednesday (3)
8. Thursday (4)
9. Friday (5)
10. Saturday (6)

Columns 11 (i.e. 10+1) to 11+N-1 (i.e. 10+N) contain the cluster shape - a 1xN column vector - values.

* A configuration file of Padaco's settings for the saved clusters.
