When downloading raw citation data by "make data", an error raised:
"Failed to get options via gdal-config: [Errno 2] No such file or directory: 'gdal-config'
A GDAL API version must be specified. Provide a path to gdal-config using a GDAL_CONFIG environment variable or use a GDAL_VERSION environment variable."

So it seems that the gdal-config is not in one of the usual places on the PATH, so Fiona was unable to find it.

To solve it:
(1) remove gdal with "conda remove gdal" (Anaconda needs to be installed first);
(2) do a fresh "conda install geopandas"
(3) run "conda activate lucky-parking-analysis" and "make data" again
(4) If an error
"No module named pip
make: *** [requirements] Error 1"
is raised:
run "python3 -m ensurepip" then run "make data"

Marie