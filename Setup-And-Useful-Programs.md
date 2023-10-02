# Setting up your bot

Go to the [Discord Developer Portal](https://discord.dev) and create a bot. Make sure it has all of the required permissions, and privileged gateway intents! You will require the message content intent if using Analog Commands.

In your index.js, write this:

```js
const Client = require("singularity-discord");
const client = new Client({ token: "INSERT TOKEN HERE", intents: 0 });

client.on("MESSAGE_CREATE", async (msg) => {
    if (msg.content === "ping") {
      client.messages.send(msg.channel_id, "pong!");
    }
});

client.login();
```

You will need to replace your token with the token you can find in the portal.<br>
To get your intents, use an [intents calculator](https://ziad87.net/intents/). **Most people can use 33281 (GUILDS, GUILD_MESSAGES, MESSAGE_CONTENT)**<br>
Run the code! If everything worked correctly, when you say ping, the bot should respond with pong.
