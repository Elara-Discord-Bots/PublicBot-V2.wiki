Welcome to the PublicBot-V2 Self hosting guide.
=================================

Getting Started.
======================
To download the bot open command prompt/powershell on your desktop or in a folder. then do 
```
git clone https://github.com/Elara-Discord-Bots/PublicBot-V2.git
```
or go to the home page press Download ZIP ![guide](https://i.imgur.com/Fdyde8H.png)

Once you have the bot downloaded open up the command prompt/powershell in the bot folder and do **npm install**

Once it installs of the required packages now comes the fun part. 

First, Go to your `bot.js` file open it in Visual Studio Code or some type of Text Editor.. I have labeled everything in there to tell you what they do.. Go to discord copy **your** User ID, Not sure on how to get your user id? --> [Click Here](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) <-- now that you have your user id you should see this in `bot.js`

```js
const bot = new CommandoClient({ 
    commandPrefix: "!", // This is the bots global prefix
    unknownCommandResponse: false, // This is so the bot doesn't reply if the command names are off
    owner: ['YOUR USER ID HERE'], // Your User ID here
    invite: "YOUR BOT SUPPORT SERVER HERE", // The Invite to your bot support server here.
});
``` 

replace owner: ['YOUR USER ID HERE'], with your user id 

Example: `owner: ["1234567890"]` 

Replace the ! in `commandPrefix: "the bot's prefix here",` 

Example: `commandPrefix: "!",`

you can add your bot support invite in `invite: "YOUR BOT SUPPORT SERVER HERE",` 

Example: `invite: "https://discord.gg/Discord-API",`

Now that is all sorted, Go to config.js file and you should see this

```js
module.exports = {
    token: "YOUR BOT TOKEN HERE",
    fortnite: "YOUR FORTNITE API KEY HERE",
    youtubeapi: "YOUR YOUTUBE API KEY HERE",
    giphy: "YOUR GIPHY API KEY HERE",
    twitch: "YOUR TWITCH API KEY HERE", 
}
```

Replace all of the `YOUR BOT TOKEN HERE, YOUTUBE FORTNITE API KEY HERE, YOUR YOUTUBE API KEY HERE, YOUR GIPHY API KEY HERE, YOUR TWITCH API KEY HERE` with your api keys, Not sure on where to get them? 

Links For the Sites to get them.. ⬇️ 

Token: [Click Here](https://discordapp.com/developers/applications/)

Fortnite API: [Click Here](https://fortnitetracker.com/site-api)

Youtube API: [Click Here](https://console.developers.google.com/projectselector/apis/credentials?supportedpurview=project)

GIPHY API: [Click Here](https://developers.giphy.com/)

Twitch API [Click Here](https://dev.twitch.tv/)

Once you get all of your API Keys and your bot's token paste them into your `config.js` file 

[**JUST A WARNING IF YOU ARE PLANING ON HOSTING YOUR BOT ON A HOSTING SITE REMOVE THESE KEYS AND REPLACE IT WITH `process.env.APINAMEHERE` AND PUT YOUR KEYS IN YOUR SITE'S .env FILE OR CONFIG VAR ETC DON'T EVER GIVE OUT YOUR BOT'S TOKEN TO ANYONE(Are you wondering why? Answer to that is that is basically giving someone full access to your bot and all of the servers your bot is in)**]

Once you have all of this done the only thing left to do now is run the bot and invite the bot to your server.

To run the bot do `node bot.js` in command prompt/powershell and it should come online shortly.

If you have any errors or need help with the bot join the support server here 

<html>
  <p>
    <a href="https://discord.gg/qafHJ63"><img src="https://canary.discordapp.com/api/guilds/499409162661396481/widget.png?style=banner2" alt="Join Discord Server"/></a>
  </p>
</html>