Client.messages.purge()

```js
Client.messages.purge("CHANNEL_ID", ["MESSAGE_ARRAY"]);
```

**Requires a channel ID and an array of messages.**

You can use [Client.fetch.messages()](https://github.com/polish-penguin-dev/Singularity/wiki/Client.fetch.messages()) to get an array of messages

⚠ You cannot purge messages older than 14 days!

BulkDeletes an array of messages