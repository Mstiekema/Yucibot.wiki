## How to install Yucibot

### Step 1: Make a folder for the bot
You can make it wherever you want it to be, just don't lose track of it.

### Step 2: Fetch the repository
You can download it from the main repo page, or you can use the command line if you are on a VPS 

`git clone https://github.com/Mstiekema/Yucibot.git .` 

### Step 3: Install node.js
Go to nodejs.org and follow the installing process. After you finish installing, open up your cmd, go to your project folder and type the following code to initialize node.js

`npm install`

You can name the things whatever your want it to be. 

### Step 4: Install npm modules
After initializing node, type in the following code:

`npm i tmi.js --save` 

`npm install bottleneck` 

`npm install cron` 

`npm install mkdirp`

`npm install require-dir`

### Step 5: Change to config file
Fill in your data and change the file name to config.js

### Step 6: Run the bot
Start the bot by typing 

`node app.js`