<div align="center">
<img src="https://i.imgur.com/ZS38i7c.png" border="0">

Paradox is based on Scythe AntiCheat and can be found [here.](https://github.com/MrDiamond64/Scythe-AntiCheat "here.")</div>
  
<div align="Left">

# <img src="https://i.imgur.com/oLD9DYy.png" border="0" width = 150>

# Enable Experiments 
To get Paradox setup and running is very straight forward, providing that gametest is enable in the world.
If gametest is not enabled on your world you will need to enable the experimental flags. The simplest way to do this is to create new world and click on the experiments tab. With in here you need to enable the experiments as shown below. 


# <img src=" https://i.imgur.com/Fn0Oq4w.png" border="0" width="500">

In order to use the !fly command you will need to enable cheats and also enable the education flag as bellow 

# <img src=" https://i.imgur.com/8k84181.png" border="0" width="500">

# Configure Op Password.
Paradox’s op command allows the user to gain access to all features of Paradox once you are opped you can re configure modules, gather information on players and what violations paradox has detected, enable and disable notifications as well as chat ranks for staff and players and so much more. 
This command is protected with a password, you need to edit the config.js file and set the password to something secure.

1. Locate the config.js file, the path for this depends on weather you have a server running the Bedrock Dedicate Server(BDS) software. the other scenario is you are running a realm or you have a local world that is setup for multiplayer.

This example will cover the path for the config.js file located on a BDS go to the following path behavior_packs\ParadoxAnt\scripts\data
Inside you will find the config.js this is the main configuration file. Scroll down to the bottom of the file and you should see the following block ` encryption: {
            password: "",
        },` 

2. Enter the password between the two "", for example `password: "MyPassword123",` 

3. Save the file and restart the server/realm.

No we can run the op command so using the example above `!op MyPassword123` and Paradox should let you know that you are opped. 

If you get an error make sure you have typed the password correctly.

# Next Steps

Now you are ready to fully utilise Paradox head over <a href="https://github.com/Pete9xi/Paradox_AntiCheat/wiki/Customization#-3">here</a> to check out all the commands and what they do, if you have any issues please log it in the discord server located  <a href="https://discord.gg/qVd53N2xhq">here.</a>

     






