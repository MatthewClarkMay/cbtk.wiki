By default the CB Response Go-Live UI only allows the user to download one file at a time using the `get <filename>` syntax. This script allows the user to supply an entire directory to download, and optionally one host, or a list of several. The `-r` flag can be used to recursively download entire directory trees.   

My intention is to soon add wildcard matching, and a config file for multi directory downloads, similar to [image_export.py](https://github.com/log2timeline/plaso/wiki/Using-image_export).   

With the config file addition an incident responder will hopefully be able to perform full initial artifact acquisitions through the CB API.   

## Usage
```
$ ./get_dir.py -h
usage: get_dir.py [-h] [-hn HOSTNAME] [-hl HOSTLIST] [-gd GET_DIRECTORY]
                  [-dst DSTPATH] [-r] [-lf LOGFILE]

Download entire directories from sensors using Carbon Black Response API

optional arguments:
  -h, --help            show this help message and exit
  -hn HOSTNAME, --hostname HOSTNAME
                        Sensor hostname
  -hl HOSTLIST, --hostlist HOSTLIST
                        Hostlist of sensors separated by newlines. Can contain
                        hostnames, IPs or CIDR ranges.
  -gd GET_DIRECTORY, --get_directory GET_DIRECTORY
                        Pull down every file in directory
                        [C:/Windows/Prefetch]
  -dst DSTPATH, --dstpath DSTPATH
                        Destination directory path for storing retrieved files
  -r, --recurse         Recursive flag for use with --get_directory
  -lf LOGFILE, --logfile LOGFILE
                        Destination log file (defaults to cwd/get_dir.log)
                        (does not truncate automatically with each program
                        execution)
```   

## Examples   
### Single Host
```
./get_dir.py -hn ACME1 -gd C:/Windows/Prefetch -dst ./pf
Downloading Directory Contents - ACME1: C:\Windows\Prefetch\
Getting: ATOM.EXE-2456D6B9.pf
Getting: CHROME.EXE-D999B1BB.pf
Getting: SVCHOST.EXE-1B05CB32.pf
...
All jobs finished - Exiting now
```   
### Multi Host
NOTE: hostlist.txt is a simple text file of hostnames, IPs, CIDR ranges, or combination of all three separated by a newline - script will ignore blank lines.   
```
 ./get_dir.py -hl hostlist.txt -gd C:/Windows/Prefetch -dst ./pf
Sensor query did not return any results - hostname:FAKEHOST
Sensor is offline - ACMEOFFLINE derived from hostname:ACMEOFFLINE
Downloading Directory Contents - ACME1: C:\Windows\Prefetch\
Downloading Directory Contents - ACME2: C:\Windows\Prefetch\
Downloading Directory Contents - ACME3: C:\Windows\Prefetch\
Getting: ATOM.EXE-2456D6B9.pf
Getting: CHROME.EXE-D999B1BB.pf
Getting: SVCHOST.EXE-1B05CB32.pf
...
All jobs finished - Exiting now
```
## Pro-Tips
### get_dir.log Sample
```
ERROR:root:Sensor query did not return any results - hostname:FAKEHOST
ERROR:root:Sensor is offline - ACMEOFFLINE derived from hostname:ACMEOFFLINE
ERROR:root:Win32 error code 0x80070003 (ERROR_PATH_NOT_FOUND) - C:\Windows\Prefetch\ - ACME2
ERROR:root:Win32 error code 0x80070003 (ERROR_PATH_NOT_FOUND) - C:\Windows\Prefetch\ - ACME3
```   
Grep out list of all hosts queried that don't exist in the CB database:   
```
grep query get_dir.log | awk -F ":" '{print $4}'
```   
Grep out list of all hosts that were offline during the collection:   
```
grep offline get_dir.log | awk -F ":" '{print $4}'
```   
Grep out list of all hosts queried on which the requested path does not exist (may need to alter if path has spaces):   
```
grep -i path_not_found get_dir.log | awk -F " " '{print $9}'
```
