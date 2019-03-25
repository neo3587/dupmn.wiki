**(Work in progress)**

On most of the explanations, `mycoin` will just be a substitute for the name of any coin and `prof_name` a substitute of any profile name, `<parameter>` will mean required and `[parameter]` will mean optional.

## dupmn profadd <profile_file> [profile_name]

Creates a new profile based on the specifications of the `profile_file`, check [Profile Creation](https://github.com/neo3587/dupmn#-profile-creation) for more info. If no `profile_name` is given, then it will use the `COIN_NAME` paramter of the `profile_file` as profile name.  

**Usage examples:**  
(supposing that we have a profile file called `AmazingCoin.dmn` and `COIN_NAME` is `AmazingCoin`)  
`dupmn profadd AmazingCoin.dmn` : now the new profile name will be `AmazingCoin`  
`dupmn profadd AmazingCoin.dmn amazing` : now the new profile name will be `amazing`  

## dupmn profdel <prof_name>

Deletes an already installed profile with `dupmn profadd`, note that it will delete absolutely everything releated with the profile, included any installed dupe (if there's any installed, it will prompt a message asking if you're sure of deleting the profile).

**Usage examples:**  
`dupmn profdel prof_name`  

## dupmn install <prof_name> [params]

Creates a new dupe based on the parameters of the profile, it will show some detailed info of the dupe after the installation is done (IP, port, rpc port, masternode private key, systemctl commands, etc).  
Optionally you can put any of these extra parameter (or even all them) when using this command:  
`-ip=IP` : Set a specific IPv4 or IPv6 for the node, if the IP can't be found in the system or it's already used then it will show a warning after the installation. Note that this parameter stills in beta state.  
`-rpcport=PORT` : Set a specific port instead of letting the script to find one by itself, it must be between 1024 and 49451 and not in use, otherwise the installation will be cancelled.  
`-privkey=KEY` : Set a specific masternode private key instead of letting the script to create a new one.  
`-bootstrap` : Use a bootstrap during the installation to completely skip the sync process (see bootstrap command).  

**Usage examples:**  
```
dupmn install prof_name
dupmn install prof_name -bootstrap
dupmn install prof_name -ip=123.234.245.189
dupmn install prof_name -ip=2a02:4f8:202:2ec5::3 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ
dupmn install prof_name -ip=123.234.245.189 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ -rpcport=12333 -bootstrap
```

## dupmn reinstall <prof_name> <number> [params]

Reinstalls a created dupe, works at the same way as [dupmn install](https://github.com/neo3587/dupmn/wiki/Commands/_edit#dupmn-install-prof_name-params) (including the optional parameters), the `<number>` parameter refers to the dupe number to reinstall, a number of a unexisting dupe will just cancel the reinstallation, the masternode private key won't change unless the `-privkey=PRIVATE_KEY` parameter is used.  

**Usage examples:**  
```
dupmn install prof_name 1
dupmn install prof_name 2 -bootstrap
dupmn install prof_name 3 -ip=123.234.245.189
dupmn install prof_name 1 -ip=2a02:4f8:202:2ec5::3 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ
dupmn install prof_name 2 -ip=123.234.245.189 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ -rpcport=12333 -bootstrap
```

## dupmn uninstall <prof_name> <number>

Uninstalls a created dupe, the `<number>` parameter refers to the dupe number to reinstall, a number of a unexisting dupe will just cancel the uninstall, all the dupes with a higher number (if there are any) will be pushed to fit the hole made by the uninstallation (uninstalling the dupe 1, will make the dupe 2 to become the 1, the 3 to become the 2, the 4 to become the 3, etc). Optionally you can put `all` instead of a number to uninstall all the dupes.

**Usage examples:**  
`dupmn uninstall prof_name 1`  
`dupmn uninstall prof_name 2`  

