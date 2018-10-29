By default the CB Response Go-Live UI only allows the user to download one file at a time using the `get <filename>` syntax. This script allows the user to supply an entire directory to download, and optionally one host, or a list of several. The `-r` flag can be used to recursively download entire directory trees.   

My intention is to soon add wildcard matching, and a config file for multi directory downloads, similar to [image_export.py](https://github.com/log2timeline/plaso/wiki/Using-image_export).   

With the config file addition an incident responder will hopefully be able to perform full initial artifact acquisitions through the CB API.   

## Usage
```
./get_dir.py -h
usage: get_dir.py [-h] [-hn HOSTNAME] [-hl HOSTLIST] [-gd GET_DIRECTORY]
                  [-dst DSTPATH] [-r] [-lf LOGFILE]

Interact with Carbon Black Response API

optional arguments:
  -h, --help            show this help message and exit
  -hn HOSTNAME, --hostname HOSTNAME
                        hostname
  -hl HOSTLIST, --hostlist HOSTLIST
                        hostlist
  -gd GET_DIRECTORY, --get_directory GET_DIRECTORY
                        Pull down every file in directory (backslashes in
                        filepath must be escaped, and directories must end in
                        a backslash) [C:\\Windows\\]
  -dst DSTPATH, --dstpath DSTPATH
                        Destination directory path for storing retrieved files
  -r, --recurse         Recursive flag for use with --list_direcrory and
                        --get_directory
  -lf LOGFILE, --logfile LOGFILE
                        Destination log file (defaults to cwd/get_dir.log)
```