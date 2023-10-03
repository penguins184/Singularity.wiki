# Examples

Here are some basic examples of using Singularity. If you are coming from Discord.JS, you can look at these to become more familiar.

### Changing the bot's status

```js
const Client = require("singularity-discord");
const client = new Client({ token: "TOKEN", intents: 33281 });

client.on("READY", async (e) => {
    console.log(`Logged in as ${e.user.username}!`);

    //Changes the status to "do not disturb".
    client.status("dnd");
});

client.login();
```

### React to a message

```js
const Client = require("singularity-discord");
const client = new Client({ token: "TOKEN", intents: 33281 });

client.on("MESSAGE_CREATE", async (msg) => {
    if(msg.content === "!react") {
       client.messages.react(msg, "👍");
    }
});

client.login();
```

### !Purge command

```js
const Client = require("singularity-discord");
const client = new Client({ token: "TOKEN", intents: 33281 });

client.on("MESSAGE_CREATE", async (msg) => {
    if (msg.content.startsWith("!purge")) {
        const amount = msg.content.slice(7);
        if(!amount) client.messages.reply(msg, ":x: You must specify an amount!");

        const messages = await client.fetch.messages(msg.channel_id, amount);
        client.messages.purge(msg.channel_id, messages);
    }
});

client.login();
```

### Get Server Avatar

```js

const client = new Client({ token: "TOKEN", intents: 33281 });

client.on("MESSAGE_CREATE", async (msg) => {
    if (msg.content === "avatar") {
      const info = await client.fetch.guild(msg.guild_id);

      client.messages.send(msg.channel_id, [{
        title: "Server Avatar",
        color: Colors.Blurple,
        image: { url: `https://cdn.discordapp.com/icons/${info.id}/${info.icon}.webp` }
      }]);
    }
});

client.login();
```