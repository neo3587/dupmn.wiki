**(Work in progress)**

On most of the explanations, `mycoin` will just be a substitute for the name of any coin and `prof_name` a substitute of any profile name, `<parameter>` will mean required and `[parameter]` will mean optional.

## dupmn profadd <profile_file> [profile_name]

Creates a new profile based on the specifications of the `profile_file`, check [Profile Creation](https://github.com/neo3587/dupmn#-profile-creation) for more info. If no `profile_name` is given, then it will use the `COIN_NAME` paramter of the `profile_file` as profile name.  

**Usage example:**  
(supposing that we have a profile file called `AmazingCoin.dmn` and `COIN_NAME` is `AmazingCoin`)  
`dupmn profadd AmazingCoin.dmn` : now the new profile name will be `AmazingCoin`  
`dupmn profadd AmazingCoin.dmn amazing` : now the new profile name will be `amazing`  

## dupmn profdel <prof_name>

Deletes an already installed profile with `dupmn profadd`, note that it will delete absolutely everything releated with the profile, included any installed dupe (if there's any installed, it will prompt a message asking if you're sure of deleting the profile).

**Usage example:**  
`dupmn profdel prof_name`  

## dupmn install <prof_name> [params]

Creates a new dupe based on the parameters of the profile, it will show some detailed info of the dupe after the installation is done (IP, port, rpc port, masternode private key, systemctl commands, etc).  
Optionally you can put any of these extra parameter (or even all them) when using this command:  
`-ip=IP` : Set a specific IPv4 or IPv6 for the node, if the IP can't be found in the system or it's already used then it will show a warning after the installation. Note that this parameter stills in beta state.  
`-rpcport=PORT` : Set a specific port instead of letting the script to find one by itself, it must be between 1024 and 49451 and not in use, otherwise the installation will be cancelled.  
`-privkey=KEY` : Set a specific masternode private key instead of letting the script to create a new one.  
`-bootstrap` : Use a bootstrap during the installation to completely skip the sync process (see bootstrap command).  

**Usage example:**  
`dupmn install prof_name`  
`dupmn install prof_name -bootstrap`  
`dupmn install prof_name -ip=123.234.245.189`  
`dupmn install prof_name -ip=2a02:4f8:202:2ec5::3 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ`  
`dupmn install prof_name -ip=123.234.245.189 -privkey=4ycrW66otZHseJTLUYnAhNZbUqmTg563SMptopudegGaJUSspeQ -rpcport=12333 -bootstrap`  


