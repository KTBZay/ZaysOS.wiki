# Welcome to the ZaysOS!

### Table Of Contents
1. Introduction 
2. Getting Started
3. Command Creating

***



# 1.1 Introduction
**Welcome to ZaysOS, this software is intented for discord bot making purposes only. You can create 3 bots at a time with this service. 
This service will help you understand on how you can create a discord bot.**

***

# 1.2 Getting Started 
How to use 5.0

Go to ./configuration.js and you will see this

```
const C = {
    user: {
        Username: "John Doe",
        Password: "",
        Port: 200
    },
    bots: {
        token1: "",
        mainbot: true,
        token2: "",
        secbot: false,
        token3: "",
        thirdbot: false
    }
}
module.exports = {
    C
}
```

in this pick a user name and password.

and also do not change the port.

in this section

```
    bots: {
        token1: "",
        mainbot: true,
        token2: "",
        secbot: false,
        token3: "",
        thirdbot: false
    }
```
Fill in the mainbots token and leave it true ths will be your primary bot.

then open terminal in the same folder then do npm run StartSyatem

***
# 1.3 Command Creating

Creating a command is quite simple using 2 packages
- fs.js
- SlashCommandBuilder (Discord.js)

```
const { SlashCommandBuilder } = require('discord.js');
const { fs } = require("node:fs")
if(!fs.existsSync('./logs/commands/'){
fs.mkdirSync('./logs/commands/')
}
module.exports = {
	data: new SlashCommandBuilder()
		.setName('ping')
		.setDescription('Replies with Pong! '),
	async execute(interaction) {
          interaction.reply("Pong");
        fs.writeFileSync('./logs/commands/discord.ping.json',`{\n"Name": "Ping", \n "Output": "Pong"}
        })	
	},
};
```