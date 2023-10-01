# Examples

Here are some basic examples of using Singularity. If you are coming from Discord.JS, you can look at these to become more familiar.

### Changing the bot's status

```js
const Client = require("Singularity");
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
const Client = require("Singularity");
const client = new Client({ token: "TOKEN", intents: 33281 });

client.on("MESSAGE_CREATE", async (msg) => {
    if(msg.content === "!react") {
       client.react(msg, "👍");
    }
});

client.login();
```