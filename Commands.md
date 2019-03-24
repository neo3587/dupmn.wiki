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

