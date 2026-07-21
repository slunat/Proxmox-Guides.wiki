Please note this entire guide is specifically created for a setup based on Debian 12 LXCs on Proxmox. If you are using any other OS or distros, you may have variances in some of the steps.

# Installation
At this moment in time, the installation guide exists on [OneDrive here](https://1drv.ms/w/s!AgClp-uqx4t7g-Bs_X3jaxlQYq811Q). It will eventually be migrated over here, but for now you can access it there, and it will be live updated.

# Updating Components
## Plex (Post v1.43)

1. Load into your container.
2. If you have previously been running and updating Plex on versions previous to 1.43, run the command 'rm /etc/apt/sources.list.d/plexmediaserver.list' to remove the old repository.
3. Create the keyrings directory if it doesn't already exist ( from a previous install) 'mkdir -p /etc/apt/keyrings'
4. Enter the following 'curl -fsSL https://downloads.plex.tv/plex-keys/PlexSign.v2.key | \ gpg --dearmor -o /etc/apt/keyrings/plexmediaserver.v2.gpg'
5. Add the new repository 'echo "deb [signed-by=/etc/apt/keyrings/plexmediaserver.v2.gpg] https://repo.plex.tv/deb public main" > /etc/apt/sources.list.d/plex.list'
6. Update the package list 'apt update'
7. Check available versions for plex 'apt policy plexmediaserver'
8. Update plex 'apt install plexmediaserver'


## Plex (Pre v1.43)

1. Load Into your Plex Container
2. Enter the command `nano /etc/apt/sources.list.d/plexmediaserver.list` to edit the plex repository.
3. Find the bottom line of the file starting with `#deb` and remove the `#` to uncomment the line. This will allow the Plex repo to be used for updates. If you wish to disable this to prevent Plex from updating when running  `apt-update` commands, simply add the `#` back to the beginning of the line
4. Press ctrl + x, they enter to save the changes to the file.
5. To install a Plex update, first run `apt-get update`. If you run into an error here saying that it can't grab the Plex release due to the lack of a public key, first verify curl is installed by running `curl --version`. If it is not installed, install it with `apt install curl`. Then run the command `curl https://downloads.plex.tv/plex-keys/PlexSign.key | apt-key add -`. Then re-run the `apt-get update` command.
6. If you wish to install available updates for your system enter `apt-get upgrade`. If you wish to install only the Plex update, enter `apt install --only-upgrade plexmediaserver`.

## Zurg
The below instructions apply only if the above user guide has been followed and the same directory names have been used.

1. Since we have configured Zurg to startup automatically, we first need to stop it. To do this, go to the screen session by entering `screen -r zurg`. Then press **ctrl + a**, then **shift + k** to kill the script. Press y to kill the screen session, which will also kill the script.
3. Enter `cd zurgfiles` to enter the zurgfiles directory
4. Enter `mv zurg zurg_old` to rename the existing zurg to zurg_old. If you would prefer to delete it, you can do so by entering `rm zurg`, but it would be better to temporarily rename it before deleting it until you have tested the updated version just in case you need to roll back. In which case, you would simply rename the file back to zurg and it will be back on the previous version.
5. Enter `ls` to view the list of files and verify the file has been succesfully renamed
6. Enter `cd` to return to the main directory
7. Enter the wget command to grab the new release. For example, `https://github.com/debridmediamanager/zurg-testing/releases/download/v0.9.3-final/zurg-v0.9.3-final-linux-amd64.zip`
8. Unzip the downloaded binary to the zurgfiles directory by entering `zurg-v0.9.3-final-linux-amd64.zip -d zurgfiles`
9. If you wish to remove the zip, you can do so by entering `rm zurg-v0.9.3-final-linux-amd64.zip`
10. At this point, you should have a new zurg file in your zurgfiles directory. YOu can check this by entering `cd zurgfiles` and entering `ls` to view the files in the folder
11. Restart your server and your should be up and running on the new version

## Plex_Debrid

1. Open the terminal enter `cd plex_debrid` to go to the plex_debrid directory.
2. Run `git pull` to grab the latest files
2. Run `pip install -r ./requirements.txt` to make sure all required dependencies are installed.
3. Restart the container. You can verify you are on the correct version by running `plex_debrid --version` 

