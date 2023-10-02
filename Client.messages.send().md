# Client.messages.send()

```js
Client.messages.send("CHANNEL_ID", "CONTENT");
```

**Requires a channel ID and the content to send.**

Supports Text and Embeds. To send an embed, pass through an object with title, description, etc. E.g.

```js
const embed = {
     title: "Sample Embed",
     description: "Example ABC",
     footer: {
           text: "12345"
     }
};

Client.messages.send("CHANNEL_ID", embed);
```

Sends a message in a channel