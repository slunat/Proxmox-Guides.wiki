This guide covers the manual install of PerPlexed without the requirement for Docker.

# Prep

1. Create your container with 1 core, minimum 5GB storage and minimum 3GB RAM. You can reduce the ram allocation to 512MB after the build process is complete. This particular guide was created using a Debian 12 container. 
2. Start your container and run the following commands to get your container up to date and install the required dependencies

`apt-get update && apt-get upgrade -y`
`apt install unzip`
`apt install nodejs npm`

# Install

1. Pull the files using `wget https://github.com/Ipmake/PerPlexed/archive/refs/heads/main.zip `
2. Unzip the downloaded archive using `unzip main.zip`
3. Enter the extracted directory by entering `cd PerPlexed-main/frontend`
4. Enter the following two commands. This process will take a while so be patient.
`npm install`
`npm run build`
5. Enter `cd..` to move to the previous folder
6. Copy the files over to the required directory using `cp -r frontend/build backend/www`
7. Enter the backed folder using `cd backend`
8. Run the command `npm install`
9. Run the following command, making sure to subtitute the IP address with the IP of your Plex server `PLEX_SERVER=http://192.168.10.1:32400 npm run dev`
10. You should now be able to access the webpage by accessing http://localip:3000 where localip is the IP address of the system or container you are running perplexed on. If you dont know the IP address of your container, you can find it by running `ip address`


