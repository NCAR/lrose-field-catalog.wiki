Processing developed by Mike Dixon and assocaited Github is located here:
https://github.com/NCAR/lrose-field-catalog

I will copy this wiki to a wiki in the above GitHub as well once this is more finalized.

For now (March 2022), we are running this processing on a RSF server (snow.eol.ucar.edu). In order to do development on this server, you'll need to be able to log in as 'rsfdata'. All editing and git push/pulls are done as 'rsfdata' which is technically linked to Mike Dixon's Git username. Obviously, we'll need to get this all switched to a DMS server in the next year if possible.

1. You need to set up the directory structure to write the raw files and catalog images. For now (March 2022), we're using project directories in

```
/scr/snow1/rsfdata/projects
```

Thus, for the examples of project=perils where there is dow8 and cow1, I'll make the following directories.

```
(snow.eol.ucar.edu) perils 154 % ls */*
cfradial/dow8:

cfradial/dowc:

cfradial/incoming:
dow6  dow7  dow8  dowc

images/catalog:
dow

logs/errors:

logs/restart:
```
2. You'll need to start editing the lrose-field-catalog git repo is in /home/rsfdata/git. First, you need to edit GetDOWorCOWRadarByFtp.py in ~/projDir/ingest/scripts. This script pulls the cfradial files from the FARM ftp site. You mostly just need to update targetDir and tmpDir for a new project. You might also need to double check the FARM ftp username and password.

3. Next, you'll want to check that you are running the correct radars in the rsfdata user crontab.

```
*/5 * * * * /home/rsfdata/git/lrose-field-catalog/projDir/ingest/scripts/GetDOWorCOWRadarByFtp.py --radar dow8 1> /dev/null 2> /dev/null
*/5 * * * * /home/rsfdata/git/lrose-field-catalog/projDir/ingest/scripts/GetDOWorCOWRadarByFtp.py --radar dowc 1> /dev/null 2> /dev/null
```

4. There are a few different catalog scripts that will then also need to be edited. ~/lrose-field-catalog/projDir/catalog/scripts/PutDowImagesToCatalog.py need a few things edited for the correct project. Then inside ~/lrose-field-catalog/projDir/catalog/scripts there are run_CIDD* configs that will need to edit for each radar for a given project.

5. Next, you'll also need to edit the project for the various param files in ~/lrose-field-catalog/projDir/catalog/params/CIDD* files. You should only need to edit the GRIDS section to change the project name and variables that FARM are sending (DBZ, VEl, RHOV, etc)

6. Edit the project names in the ~/lrose-field-catalog/projDir/system/params/project_info file to reflect the new project name. This will ensure that the LDataWriter is finding the data properly once new data has been added to the server.

7. Push all your changes to origin main to keep the lrose-field-catalog repo up to date.
