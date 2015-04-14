# File Staging

Our ASyncRE work-unit submission script (see below) uses a customized version of BOINC's file staging command tool which allows for different source and destination file names. The syntax is:

```bin/stage_file_v2 sourcepath destination```

where ```sourcepath``` is the path of the file being staged in and ```destination``` the name under which it will be known to BOINC. Unlike the default ```stage_file``` command, ```stage_file_v2``` always copies the file instead of moving it. 
 
# ASyncRE Work-Unit Assimilator

# Work-unit submission script (for IMPACT backend)

