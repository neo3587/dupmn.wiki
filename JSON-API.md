** **This wiki page is under construction and refers to a BETA feature of the script** **

# dupmn JSON API

The dupmn script can optionally print a JSON with the command results, it just requires to redirect the third file descriptor like this:
```
dupmn command 3> output_file.json
```
Now the JSON output will be inside the `output_file.json`. If you want to print it to the console screen use this:
```
dupmn command 3>&1
```
Note that this will combine the typical command console outputs with the JSON output, to just print the JSON output into to the command console use this:  
```
dupmn command 3>&1 &> /dev/null
```

All the JSON outputs have no spaces and newlines, in this wiki page they will be shown with them to make it more readable.

# Index

- [Generic JSON error structure](#generic-json-error-structure)
- [dupmn profadd <profile_file> [new_profile_name]](#profadd)
- [dupmn profdel <prof_name>](#profdel)
- [dupmn install <prof_name> [params...]](#install)
- [dupmn reinstall <prof_name> <node> [params...]](#reinstall)
- [dupmn uninstall <prof_name> <node...|all>](#uninstall)
- [dupmn bootstrap <prof_name> <node_1> <node_2>](#bootstrap)
- [dupmn iplist](#iplist)
- [dupmn ipadd <ip> <netmask> [interface]](#ipadd)
- [dupmn ipdel <ip> <netmask> [interface]](#ipdel)
- [dupmn rpcchange <prof_name> <node> [port]](#rpcchange)
- [dupmn systemctlall <prof_name> <command>](#systemctlall)
- [dupmn list [prof_names...] [params...]](#list)
- [dupmn swapfile <size_in_mbytes>](#swapfile)
- [dupmn checkmem](#checkmem)
- [dupmn help](#help)
- [dupmn update](#update)

## <a name = "generic-json-error-structure"></a> Generic JSON error structure

All the errors comes with at least with a `errcode` property with a unique number for each type of error and a `error` property that contains the error message.

```
{ 
    "error": "no command inserted", 
    "errcode": 1 
}
```

The following error codes are shared with almost all the commands, the specific errors for each command are described in their own sections and may contain extra properties.

#### <a name = "err-general"> General

These errors can appear on any command:

`{ "errcode": 1 }` : No command inserted.  
`{ "errcode": 2 }` : Unknown command inserted.  
`{ "errcode": 3 }` : Not enough parameters passed to the command (\*).  

#### <a name = "err-profile"> Loading a profile 

These errors can appear on commands that requires a profile name:

`{ "errcode": 100 }` : Profile hasn't been added.  
`{ "errcode": 101 }` : Profile conf has been modified with a wrong parameter.  
`{ "errcode": 102 }` : dupmn.conf has been modified with a wrong parameter.  
`{ "errcode": 103 }` : coin daemon binaries can't be found (\*).  
`{ "errcode": 104 }` : coin cli binaries can't be found (\*).  

#### <a name = "err-dupe"> Selecting a dupe

These errors can appear on commands that requires a number to select a dupe number:

`{ "errcode": 200 }`  : Provided parameter is not a number.  
`{ "errcode": 201 }` : Reference to the main node not allowed (\*).  
`{ "errcode": 202 }` : Provided dupe number doesn't exists.  

#### <a name = "err-ip"> Using a ip

These errors can appear on commands that requires a IP:

`{ "errcode": 300 }` : Provided parameter has not a IPv4 or IPv6 structure.  

*(\*) : Some commands won't trigger this error.*

## <a name = "profadd"></a> dupmn profadd <profile_file> [new_profile_name]

```
{
    "message": "profile successfully added",
    "retcode": 0
}
```

`retcode`: has 4 possible values depending on the `COIN_SERVICE` parameter of the `<profile_file>`:  
`"retcode": 0` : Everything ok.  
`"retcode": 1` : There was a existing service with the coin name and has been set as `COIN_SERVICE`.  
`"retcode": 2` : Tried to create a profile but the binaries (cli or daemon) couldn't be found.  
`"retcode": 3` : Created and set a new service for the profile.  

#### Possible errors

`{ "errcode": 400 }` : Provided `<profile_file>` doesn't exists.  
`{ "errcode": 401 }` : Provided `<profile_file>` is missing required parameter.  
`{ "errcode": 402 }` : Provided `<profile_file>` is missing a value of a required parameter.  
`{ "errcode": 403 }` : Attempted to use a reserved name as profile name (meanwhile only `dupmn.conf` is reserved).  

## <a name = "profdel"></a> dupmn profdel <prof_name>

```
{
    "message": "profile successfully deleted",
    "deleted": true,
    "count": 0
}
```

`deleted`: can only be false if the profile deletion is cancelled by the user (redirecting the output to /dev/null will proceed to the deletion without asking the user).  
`count`: the number of deleted dupes (if any was deleted).  

#### Possible errors
[`loading a profile`](#err-profile) (can't trigger errcodes 103 and 104).

## <a name = "install"></a> dupmn install <prof_name> [params...]

```
{
    "message": "dupe successfully installed",
    "ip": "123.234.75.189",
    "port": 4000,
    "rpc": 4001,
    "privkey": "91asdASDaSdR4nd0mK3YStr1nG",
    "dup": 1,
    "retcode": 0
}
```

`ip` and `port` might be null depending on the main node .conf file (extremely rare).  
`dup`: number of the installed dupe.  
`retcode`: works as a 3-bit array (values from 0 to 7):  
`"retcode": 0`: all ok.  
`"retcode": 1`: bootstrap couldn't be applied (can only appear with bootstrap flag).  
`"retcode": 2`: warning: used IP is being used by another dupe (can only appear with the ip flag).  
`"retcode": 3`: retcodes 1 and 2.  
`"retcode": 4`: warning: used IP doesn't seems to belong to this computer (can only appear with the ip flag).  
`"retcode": 5`: retcodes 1 and 4.  
`"retcode": 6`: retcodes 2 and 4.  
`"retcode": 7`: retcodes 1, 2 and 4.  

#### Possible errors
[`loading a profile`](#err-profile).  
`{ "errcode": 500 }` : Can't find coin config.  
`{ "errcode": 501 }` : A profile with FORCE_LISTEN=1 requires a IP when installing a dupe.  

## <a name = "reinstall"></a> dupmn reinstall <prof_name> <node> [params...]

It has the exact same JSON outputs as [`dupmn install`](#err-profile).  

## <a name = "uninstall"></a> dupmn uninstall <prof_name> <node...|all>

```
{
    "message": "dupe/s successfully uninstalled",
    "count": 4,
    "dupes": [ 1, 2, 3, 4 ]
}
```

`dupes` is just an array with the id of the deleted dupes

#### Possible errors
[`loading a profile`](#err-profile).  
[`selecting a dupe`](#err-dupe). 

## <a name = "bootstrap"></a> dupmn bootstrap <prof_name> <node_1> <node_2>

```
{
    "message": "bootstrap applied",
    "origin": {
        "node": 0
        "reenabled": false
    },
    "destiny": {
        "node": 1
        "reenabled": true
    }
}
```

`reenabled` will be true if the selected node was enabled during the command execution and could be stopped & re-enabled again.

#### Possible errors
[`loading a profile`](#err-profile).  
[`selecting a dupe`](#err-dupe).  
`{ "errcode": 600 }` : Cannot use the same node for bootstrap (node_1 and node_2 are the same).  
`{ "errcode": 601 }` : Main node must be manually stopped for the bootstrap (COIN_SERVICE doesn't exists in the profile and the main node is not stopped).  

## <a name = "iplist"></a> dupmn iplist

## <a name = "ipadd"></a> dupmn ipadd <ip> <netmask> [interface]

## <a name = "ipdel"></a> dupmn ipdel <ip> <netmask> [interface]

## <a name = "rpcchange"></a> dupmn rpcchange <prof_name> <node> [port]

## <a name = "systemctlall"></a> dupmn systemctlall <prof_name> <command>

## <a name = "list"></a> dupmn list [prof_names...] [params...]

## <a name = "swapfile"></a> dupmn swapfile <size_in_mbytes>

## <a name = "checkmem"></a> dupmn checkmem

## <a name = "help"></a> dupmn help

## <a name = "update"></a> dupmn update
