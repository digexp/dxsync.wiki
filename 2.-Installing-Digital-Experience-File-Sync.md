You can install Digital Experience File Sync on your Windows, OSX, or Linux workstation so that you can upload theme files to a remote server.
### Procedure
1. Install node.js. You must have Node V0.12 to install Digital Experience File Sync. 
* If you are using Windows or OSX, [download node.js](https://nodejs.org/download/) and use the appropriate installer for your system. 
* If you are using Linux, find the appropriate installation script on Github. If you are not a root user, add sudo to the beginning of the command. For example, the following command calls the installation script as a root user: 
     
     `sudo curl https://raw.githubusercontent.com/creationix/nvm/v0.23.3/install.sh | bash`
 
Then, run the following command to install node.js:

     `nvm install 0.12`

2. Verify that node.js is installed by running the following commands: 

     `node -v`

     `npm -v`

3. Download the newest stable release of [Digital Experience File Sync](https://github.com/digexp/dxsync).
4. Extract the file.
5. Change to the extracted directory and run `install.cmd` if you are using Windows or `install.sh` for Linux or OSX.