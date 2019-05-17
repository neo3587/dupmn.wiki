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

## JSON structure

### Generic error structure

All the errors comes with at least with a `errcode` property with a unique number for each type of error and a `error` property that contains the error message.
The following error codes are shared with almost all the commands, the specific errors for each command are described in their own sections and may contain extra properties.

#### General

These errors can appear on any command

`{ "errcode": 1 }`  
`{ "errcode": 2 }`  
`{ "errcode": 3 }`  

#### Loading a profile 

These errors can appear on commands that requires a profile name

`{ "errcode": 1 }`  
`{ "errcode": 2 }`  
`{ "errcode": 3 }`  
`{ "errcode": 4 }`  
`{ "errcode": 5 }`  

#### Selecting a dupe

These errors can appear on commands that requires a number to select a dupe number

`{ "errcode": 6 }`  
`{ "errcode": 7 }`  
`{ "errcode": 8 }`  

#### Using a ip

These errors can appear on commands that requires a IP

`{ "errcode": 9 }`  
