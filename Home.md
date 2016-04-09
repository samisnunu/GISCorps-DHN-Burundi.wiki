# Welcome to the GISCorps-DHN-Burundi wiki!

**To run the scripts:**

1- Prepare the csv file that contains the data needed to import into OSM server.

2- Run the script 'csv2osm.py', the output is a .osm file.

3- Run the script 'osm2change-python2.py', the output is a .osc file, that will contain the osm data classified into (create, modify, or delete) changes actions.

4-Run the script 'upload-python2.py', will upload the content of the .osc file, and generats a .diff.xml file as a response from the OSM server of the result of the import process.