This page is designed to be a quicker reference for useful commands when using a linux terminal, specifically with commands useful for working with zCFD.

Anything prefixed with a `$` indicates a user variable of some sort. It could be a filename, the name of a directory you want to create, the name of a file you want to copy, you should change this to match the name (case sensitive) and remove the `$`. For example:

I want to copy `test.py` into the directory `/home/user/Documents`:

`cp test.py /home/user/Documents`


***


## Navigating Directories

`pwd` - 'Print Working Directory', display the path to the current directory you are in

`cd` - 'Change Directory', move to another directory. Either use a relative path such as `cd Documents/`, or an absolute path such as `cd /home/user/Documents/` or `cd ~/Documents`
> `cd ../` moves up a directory level - `../` is shorthand for the directory one level above the current

> `cd .` is moves nowhere - `.` is shorthand for the current directory (used more in `cp`, `mv`, etc...)

> `cd` by itself will take you back to your home directory (depicted by a `~/` at the beginning of the command line, and is shorthand for `/home/user/`)


`ls` - 'List', List the files in the current directory

> `ls -l` List, long format-  Will display additional information about the files and directories within the current directory- their size, when they were last edited, their type etc... 

> `ls -a` List, all- Will display all files in the current directory (including hidden ones with a prefix of `.` such as `.bashrc`

`mkdir $DIRECTORY_NAME` - 'Make Directory', create a new directory with the name specified


***


## Manipulating files
`cp $PATH_TO_FILE $PATH_TO_DESIRED_LOCATION` - 'Copy', copy the file `$PATH_TO_FILE` to the location `$PATH_TO_DESIRED_LOCATION`

> `cp /home/user/Documents/test.py .` - Copy the file `/home/user/Documents/test.py` to my current location.

> `cp -r /home/user/Documents .` - Copy recursively, the entire contents of `/home/user/Documents/` to my current location.

`mv`
`rm`
`head`
`tail`
`cat`
`vi`
`nano`


***


## Remote Connections
`ssh user@host`


***


## zCFD Commands
`source $ZCFD_HOME/bin/activate`
`run_zcfd -n $NTASKS -p $PROBLEM -c $CASE`
`validate_input $CASE -m $PROBLEM`
`h5ls -r $PROBLEM`
`zdeactivate`