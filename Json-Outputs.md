** **This wiki page is under construction and refers to a unreleased feature of the script** **

# dupmn JSON outputs

The dupmn script can optionally print a json with the command results, it just requires to redirect the third file descriptor like this:
```
dupmn command 3> output_file.json
```
Now the json output will be inside the `output_file.json`. If you want to print it to the console screen use this:
```
dupmn command 3>&1
```
Note that this will combine the typical command console outputs with the json output, to just print the json output into to the command console use this:  
```
dupmn command 3>&1 &> /dev/null
```

All the JSON outputs have no spaces and newlines, in this wiki page they will be shown with them to make it more readable.

# Index

- [Generic JSON error structure](#generic-json-error-structure)
- [dupmn profadd <profile_file> [new_profile_name]](#dupmn-profadd)

## <a name = "generic-json-error-structure"></a> Generic JSON error structure

All the errors comes with at least with a `errcode` property with a unique number for each type of error and a `error` property that contains the error message.

```
{ 
    "error": "no command inserted", 
    "errcode": 1 
}
```

The following error codes are shared with almost all the commands, the specific errors for each command are described in their own sections and may contain extra properties.

#### General

These errors can appear on any command:

`{ "errcode": 1 }` : No command inserted.  
`{ "errcode": 2 }` : Unknown command inserted.  
`{ "errcode": 3 }` : Not enough parameters passed to the command (\*).  

#### Loading a profile 

These errors can appear on commands that requires a profile name:

`{ "errcode": 100 }` : Profile hasn't been added.  
`{ "errcode": 101 }` : Profile conf has been modified with a wrong parameter.  
`{ "errcode": 102 }` : dupmn.conf has been modified with a wrong parameter.  
`{ "errcode": 103 }` : coin daemon binaries can't be found (\*).  
`{ "errcode": 105 }` : coin cli binaries can't be found (\*).  

#### Selecting a dupe

These errors can appear on commands that requires a number to select a dupe number:

`{ "errcode": 200 }`  : Provided parameter is not a number.  
`{ "errcode": 201 }` : Reference to the main node not allowed (\*).  
`{ "errcode": 202 }` : Provided dupe number doesn't exists.  

#### Using a ip

These errors can appear on commands that requires a IP:

`{ "errcode": 300 }` : Provided parameter has not a IPv4 or IPv6 structure.  

*(\*) : Some commands won't trigger this error.*

## Command outputs

### <a name = "dupmn-profadd"></a> dupmn profadd <profile_file> [new_profile_name]

```
{
    "message": "profile successfully added",
    "retcode": 0
}
```

`retcode` value has 4 possible values depending on the `COIN_SERVICE` parameter of the `<profile_file>`:  
`"retcode": 0` : Everything ok.  
`"retcode": 1` : There was a existing service with the coin name and has been set as `COIN_SERVICE`.  
`"retcode": 2` : Tried to create a profile but the binaries (cli or daemon) couldn't be found.  
`"retcode": 3` : Created and set a new service for the profile.  

 #### Possible errors

`{ "errcode": 400 }` : Provided `<profile_file>` doesn't exists.  
`{ "errcode": 401 }` : Provided `<profile_file>` is missing required parameter.  
`{ "errcode": 402 }` : Provided `<profile_file>` is missing a value of a required parameter.  
`{ "errcode": 403 }` : Attempted to use a reserved name as profile name (meanwhile only `dupmn.conf` is reserved).  

