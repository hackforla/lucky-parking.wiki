# Getting Started

The dataset that our project is built around is the City of Los Angeles parking citation open dataset: https://data.lacity.org/A-Well-Run-City/Parking-Citations/wjz9-h9np. They have an API that you can fetch data from here: https://dev.socrata.com/foundry/data.lacity.org/wjz9-h9np.

The fastest way to get started analyzing the Los Angeles parking citation dataset is to use our [Google Colab Notebooks](https://drive.google.com/drive/folders/186yE1Ws8ZoiidWfvl9KeooFeylEFIfvX?usp=sharing): [Raw Data Notebook](https://colab.research.google.com/drive/1AlgwmHMcqMuml9wUc5uBrNKQ0t0xf5AF?usp=sharing), [Cleaned Data Notebook](https://colab.research.google.com/drive/1aFt0tlxruwInPzqvQQ_rikEhTeSgRD1D?usp=sharing). To get access, reach out to a Lucky Parking project lead and have them add your email to the Lucky Parking Google Drive.

We also have code in our repository dedicated to helping volunteers analyze the dataset, found in the [citation-analysis](https://github.com/hackforla/lucky-parking/tree/citation-analysis) branch. Check out the [readme](https://github.com/hackforla/lucky-parking/tree/citation-analysis#readme) for the citation-analysis branch on how to use it.


# Installation notes for using the citation-analysis Makefile:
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