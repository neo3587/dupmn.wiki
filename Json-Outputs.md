** **This wiki page is under construction and refers to a unreleased feature of the script** **

The dupmn script can optionally print a json with the command results, it just requires to redirect the third file descriptor like this:
```
dupmn command 3 > output_file.json
```
Now the json output will be inside the `output_file.json`. If you want to print it to the console screen use this:
```
dupmn command 3>&1
```
Note that this will combine the typical command console outputs with the json output, to just print the json output into to the command console use this:  
```
dupmn command 3>&1 &> /dev/null
```

### Generic json error outputs

#### Loading a profile 
`{ "errcode": 1 }`  
`{ "errcode": 2 }`  
`{ "errcode": 3 }`  
`{ "errcode": 4 }`  
`{ "errcode": 5 }`  

#### Selecting a dupe

`{ "errcode": 6 }`  
`{ "errcode": 7 }`  
`{ "errcode": 8 }`  

#### Using a ip

`{ "errcode": 9 }`  

#### General

`{ "errcode": 10 }`  
`{ "errcode": 11 }`  
`{ "errcode": 12 }`  