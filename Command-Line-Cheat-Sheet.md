This page is designed to be a quicker reference for useful commands when using a linux terminal, specifically with commands useful for working with zCFD

## Navigating Directories

`pwd`
`cd`
`ls`
`mkdir`

## Manipulating files
`cp`
`mv`
`rm`
`head`
`tail`
`cat`
`vi`
`nano`

## Remote Connections
`ssh user@host`

## zCFD Commands
`source $ZCFD_HOME/bin/activate`
`run_zcfd -n $NTASKS -p $PROBLEM -c $CASE`
`validate_input $CASE -m $PROBLEM`
`h5ls -r $PROBLEM`
`zdeactivate`