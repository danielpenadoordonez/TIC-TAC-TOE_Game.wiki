# Installation
To install the game you need to have Fedora Linux running on a physical or virtual machine and sudo permissions. Once that is ready, run the following commands to download the installer:

```
cd ~/Downloads
sudo dnf install wget -y
wget https://github.com/danielpenadoordonez/TIC-TAC-TOE_Game/releases/download/installer/tctctoe_installer.tgz
```
Then unzip the folder and go inside:

```
tar -xzvf tctctoe_installer.tgz
cd tctctoe_installer
```

Run the installer software with the following command:

```
sudo ./tctctoe_installer --install --user=$(whoami)
```

After this command completes, the game has been deployed and is ready to be used. Run the following command to get the IP address of the server:

```
hostname -I | cut -d " " -f 1
```

Open the browser and paste the IP address to access the game.


# Update
When there is a new version of the game, navigate to the installer folder and run the tool with the `--update` option:

```
cd ~/Downloads/tctctoe_installer
./tctctoe_installer --update
```

After the command completes, you can access and use the new version of the game.


# Uninstall
If you want to completely uninstall the game, run the installer tool with the `--delete` option:

```
cd ~/Downloads/tctctoe_installer
./tctctoe_installer --delete
```


