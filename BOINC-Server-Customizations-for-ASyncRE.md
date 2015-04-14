# File Staging

Our ASyncRE work-unit submission script (see below) uses a customized version of BOINC's file staging command tool which allows for different source and destination file names. The syntax is:

```bin/stage_file_v2 sourcepath destination```

where ```sourcepath``` is the path of the file being staged in and ```destination``` the name under which it will be known to BOINC. Unlike the default ```stage_file``` command, ```stage_file_v2``` always copies the file instead of moving it. 

The modified file staging command: [[stage_file_v2|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/stage_file_v2]]

# ASyncRE ```create_work```

BOINC's default ```create_work``` tool has been modified to return the work unit id in stdout. This is needed by ASyncRE's BOINC transport module.

The modified ```create_work``` command: [[create_work|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/create_work]]

# ASyncRE Work-Unit Assimilator

We developed a custom assimilator for ASyncRE work units called [[async_re_assimilator|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/assimilator]]. It relies on the work unit name identifier following the pattern ```"^(.+)_r([0-9]+)_c([0-9]+)"```, where the first pattern group is the ASyncRE job name 

# Work-unit submission script (for IMPACT backend)

