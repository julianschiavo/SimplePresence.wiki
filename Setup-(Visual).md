This is a guide than anyone (even if you don't know how to use the command line) can use to install and use SimplePresence!

> ⚠️ If you get any errors that are not mentioned in this guide, please click [here](https://github.com/justdotJS/SimplePresence/wiki/faq) for a list of common errors. If you don't find your error, please join the [Discord Server](https://discord.gg/63fjHjF) and ask for help in #support.

# Downloading
1. To download SimplePresence, you will need to `clone` the repository. The simplest way to do this, for beginners, is to use [GitHub Desktop](https://desktop.github.com/). 
2. Install it.
3. Go to File > Clone Repository, then click the URL, and paste in `justdotJS/SimplePresence` in the URL field.

![github desktop screenshot](https://cdn.discordapp.com/attachments/252296452708106240/386019064558125057/Screen_Shot_2017-11-30_at_9.01.37_PM.png)

# Title and Images
1. First, create an application at Discord's [New App page](https://discordapp.com/developers/applications/me/create). 
2. Set the App Name to the title of your Rich Presence playing status. For example, if you want `Playing with discord`, set the app name to `with discord`. You don't need to set a Redirect URI, Description, or App Icon, just click Create App.
![New App screenshot](https://cdn.discordapp.com/attachments/252296452708106240/386019275078369280/Screen_Shot_2017-11-30_at_9.02.34_PM.png)

3. Next, click Enable Rich Presence here:
![Enable Rich Presence screenshot](https://cdn.discordapp.com/attachments/252296452708106240/386037025310244865/Screen_Shot_2017-11-30_at_10.09.22_PM.png)

## Uploading Images
Now you can upload your images. 
1. Scroll down to this part:
![Rich Presence Assets](https://cdn.discordapp.com/attachments/252296452708106240/386038070094331906/Screen_Shot_2017-11-30_at_10.17.18_PM.png)

2. You must upload one Large image. However, a small image is optional. Name it whatever you want, then click Upload Asset.
![Uploading Assets](https://cdn.discordapp.com/attachments/252296452708106240/386038556570943489/Screen_Shot_2017-11-30_at_10.18.31_PM.png)

3. Now you should have 1 or 2 assets:
![Uploaded Assets](https://cdn.discordapp.com/attachments/252296452708106240/386307081134800903/Screen_Shot_2017-12-01_at_4.06.15_PM.png)

# Setting Up SimplePresence
1. Now that you have uploaded your images and set a title, it's time to set up your Rich Presence. 
2. Go back to GitHub Desktop, and go to Repository > Show in Finder/Explorer. 
3. A Finder/File Explorer window should open at the SimplePresence directory. 
4. Duplicate the `config.json.example` file, then rename it to `config.json`.  
5. Now, open config.json in a code editor.
> ℹ️ We strongly recommend using [Atom](https://atom.io/).

6. You should see something like this:
![Original config.json](https://cdn.discordapp.com/attachments/252296452708106240/386041181123117064/Screen_Shot_2017-11-30_at_10.29.39_PM.png)
7. First, set the `Client ID`. 
8. Go back to the Discord Developer Application page where you uploaded the images, and scroll to the top. You can find the Client ID here:
![Client ID](https://cdn.discordapp.com/attachments/252296452708106240/386041811204046851/Screen_Shot_2017-11-30_at_10.31.55_PM.png)  
9. Now, set the `details` and `state`. Below, you can see which is which:
![example](https://cdn.discordapp.com/attachments/252296452708106240/386304588363464704/Screen_Shot_2017-12-01_at_3.56.22_PM.png)  
10. Now, its time to set up the `imageConfig`. Set the `smallKey` and `largeKey` to the names you used when you uploaded the images. 
11. In this example, `smallKey` is `discordcanary` and `largeKey` is `eyes`:
![small and large keys](https://cdn.discordapp.com/attachments/252296452708106240/386307081134800903/Screen_Shot_2017-12-01_at_4.06.15_PM.png)  
> ℹ️ If you don't want a small image, set `smallKey` to `none`.

This is our (example) finished config.json:
![config](https://cdn.discordapp.com/attachments/252296452708106240/386656832917209091/Screen_Shot_2017-12-02_at_3.15.53_PM.png)

# Setup
It's now time to set up SimplePresence. 
1. If you are on macOS, open Terminal. If you are on Windows, open PowerShell or cmd.exe (Administrator).  
2. Now, go to the SimplePresence directory, using the `cd` command.
> ℹ️ On macOS, this will look like `cd /Users/advaith/Documents/GitHub/SimplePresence`. On Windows, this will look like `cd C:\Users\advaith\Documents\GitHub\SimplePresence`.

> ℹ️ You will need npm/node.js. To check if you have npm, run `npm -v`. If it returns an error, download node.js [here](https://nodejs.org/en/download).

3. Now, run `npm i`.
![npm i](https://cdn.discordapp.com/attachments/252296452708106240/386659062235791371/Screen_Shot_2017-12-02_at_3.24.48_PM.png)  
> ⚠️ If you get the error `No git binary found in $PATH`, download `git` [here](https://git-scm.com/downloads).
4. Now, SimplePresence should be fully set up. Run `npm run custom` to launch SimplePresence.
> ⚠️ If you get the error `Electron failed to install correctly`, try `npm install electron`, and do `npm run start` again.

![npm run custom](https://cdn.discordapp.com/attachments/252296452708106240/386659926283517953/Screen_Shot_2017-12-02_at_3.28.22_PM.png)

5. The SimplePresence window should look like this:
![SimplePresence Window](https://cdn.discordapp.com/attachments/252296452708106240/386660053064876032/Screen_Shot_2017-12-02_at_3.28.45_PM.png)  
6. And when you check your playing status, it should look like this:
![Rich presence playing status](https://cdn.discordapp.com/attachments/252296452708106240/386662767186280448/Screen_Shot_2017-12-02_at_3.29.45_PM.png)

# Updating SimplePresence
To update SimplePresence, simply go to GitHub Desktop, and click this button:
![Pull origin](https://cdn.discordapp.com/attachments/252296452708106240/386816196483481610/unknown.png)
> ℹ️ Don't worry, updating SimplePresence won't remove any of your settings.

# Integrations and Customizations
You have now completed the SimplePresence guide! However, SimplePresence has many features not covered in this guide. Use the links below to check them out:
- [Integrations](https://github.com/justdotJS/SimplePresence/wiki/services)
- [Packaging](https://github.com/justdotJS/SimplePresence/wiki/customization#easyrpc-as-a-package)
- [Timestamps](https://github.com/justdotJS/SimplePresence/wiki/customization#using-timestamps)