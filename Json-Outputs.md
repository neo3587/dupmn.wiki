** **This wiki page is under construction and refers to a unreleased feature of the script** **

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

## Generic JSON error structure

All the errors comes with at least with a `errcode` property with a unique number for each type of error and a `error` property that contains the error message.
The following error codes are shared with almost all the commands, the specific errors for each command are described in their own sections and may contain extra properties.

#### General

These errors can appear on any command:

`{ "errcode": 1 }` : No command inserted.  
`{ "errcode": 2 }` : Unknown command inserted.  
`{ "errcode": 3 }` : Not enough parameters passed to the command (\*).  

#### Loading a profile 

These errors can appear on commands that requires a profile name:

`{ "errcode": 4 }` : Profile hasn't been added.  
`{ "errcode": 5 }` : Profile conf has been modified with a wrong parameter.  
`{ "errcode": 6 }` : dupmn.conf has been modified with a wrong parameter.  
`{ "errcode": 7 }` : coin daemon binaries can't be found (\*).  
`{ "errcode": 8 }` : coin cli binaries can't be found (\*).  

#### Selecting a dupe

These errors can appear on commands that requires a number to select a dupe number:

`{ "errcode": 9 }`  : Provided parameter is not a number.  
`{ "errcode": 10 }` : Reference to the main node not allowed (\*).  
`{ "errcode": 11 }` : Provided dupe number doesn't exists.  

#### Using a ip

These errors can appear on commands that requires a IP:

`{ "errcode": 12 }` : Provided parameter has not a IPv4 or IPv6 structure.  

*(\*) : Some commands won't trigger this error.*

profadd => 13-16  
profdel => load_profile  
install => load_profile + ip + 17  
reinstall => load_profile + ip + 17  
uninstall => load_profile + dupe  
bootstrap => load_profile + dupe  
iplist => none  
ipadd => ip + 18-22 + 24  
ipdel => ip + 18-21 + 23-24 
