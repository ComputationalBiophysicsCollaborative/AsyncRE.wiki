# File Staging

Our ASyncRE work-unit submission script (see below) uses a customized version of BOINC's file staging command tool which allows for different source and destination file names. The syntax is:

```bin/stage_file_v2 sourcepath destination```

where ```sourcepath``` is the path of the file being staged in and ```destination``` the name under which it will be known to BOINC. Unlike the default ```stage_file``` command, ```stage_file_v2``` always copies the file instead of moving it. 

The modified file staging command: [[stage_file_v2|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/stage_file_v2]]

# ASyncRE ```create_work```

BOINC's default ```create_work``` tool has been modified to return the work unit id in stdout. This is needed by ASyncRE's BOINC transport module.

The modified ```create_work``` command: [[create_work|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/create_work]]

# ASyncRE Work-Unit Assimilator

We developed a custom assimilator for ASyncRE work units called [[async_re_assimilator|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/assimilator]]. It relies on the work unit name identifier following the pattern ```"^(.+)_r([0-9]+)_c([0-9]+)"```, where the first pattern group is the ASyncRE job name (```jobname```, the second is the replica number ```R``` and the third is the cycle number ```N``` (the work unit identifier created by ASyncRE is also followed by a unique uuid).

Given this information the assimilator places the output files of the work unit in the directory  ```async_re/jobname/rR/``` in the project directory with the cycle number appended (```jobname_N.out```, ```jobname_rcpt_N.dms```, etc.).

See [[async_re_assimilator|https://github.com/ComputationalBiophysicsCollaborative/AsyncRE/tree/master/examples/boinc/assimilator]]

# Work-unit submission script (for IMPACT/BEDAM backend)

The ASyncRE IMPACT module issues a launch of the ```runimpact``` script (which is expected to be in the directory where ASyncRE is launched). An example of a ```runimpact``` script for BOINC is given below. It takes as arguments the working directory, the job name, the replica number and the cycle number. It returns the work unit id assigned by BOINC as returned by ```create_work_v2```.

```bash
 #!/bin/bash
app="main1m"
wdir=$1
job=$2
repl=$3
cycle=$4
cyclem1=`expr ${cycle} - 1`

id=`cat /proc/sys/kernel/random/uuid`

#main dms file, assume it has been staged in at setup time
maindms1=${job}_rcpt.dms
maindms2=${job}_lig.dms

rest1=${job}_restdist.dat
rest2=${job}_restangl.dat

inpfilesrc=${wdir}/${job}_${cycle}.inp
inpfiledest=${job}_r${repl}_c${cycle}_${id}.inp

rstfilesrc=${wdir}/${job}_${cyclem1}.rst
rstfiledest=${job}_r${repl}_c${cyclem1}_${id}.rst

echo "bin/stage_file_v2 $inpfilesrc $inpfiledest" >&2
bin/stage_file_v2 $inpfilesrc $inpfiledest
echo "bin/stage_file_v2  $rstfilesrc $rstfiledest" >&2
bin/stage_file_v2 $rstfilesrc $rstfiledest

wuname="${job}_r${repl}_c${cycle}_${id}"

echo "bin/create_work_v2 --appname main1m --wu_name "$wuname" --wu_template templates/main1mb_in \\
--result_template templates/main1mb_out  --rsc_fpops_est 36000e9  --rsc_fpops_bound 36000e11 \\
$inpfiledest paramstd.dat agbnp2.param.O2 $maindms1 $main1dms2 $rstfiledest $rest1 $rest2" >&2

bin/create_work_v2 --appname main1m --wu_name "$wuname" --wu_template templates/main1mb_in \\
--result_template templates/main1mb_out --rsc_fpops_est 36000e9  --rsc_fpops_bound 36000e11 \\
$inpfiledest paramstd.dat agbnp2.param.O2  $maindms1 $maindms2 $rstfiledest $rest1 $rest2
```