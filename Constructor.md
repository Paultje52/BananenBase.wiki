
To use the BananenBase, you must call a BananenBase class constructor (https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Classes).

Loading the BananenBase package:
```js
const BananenBase = require("bananenbase");
```

Next, you need to construct BananenBase.

```js
// Requireing the package
const BananenBase = require("bananenbase");

// Constructing the base
new BananenBase({
  // Data
});
```


# Options
## Token
The token is required. This is the password for your discord bot. Click [here](token) for more information.
```js
new BananenBase({
  token: "TOKEN"
});
```

## Bot
If you want extra code in your bot, you can use the variable `bot`. This has to be a function and will be called with the discord.js client.
```js
new BananenBase({
  bot: function (client) {
    // Do things...
  }
});
```

## Database
You can attach a database to your bot with only a couple of options. Click [here](databases) for more information about the different databases.

In this example, I will use a keyv SQLite database.
```js
new BananenBase({
  database: {
    package: "keyv",
    type: "sqlite",
    code: `${process.cwd()}/database.sqlite`
  }
});
```

## Botconfig
You can add a bot config to the BananenBase. You can access the config everywhere with `client.config`. There are a couple of options required in the config. This is an example config object, only with the required options. It's a separate file. For more information about the config, click [here](config).

For more information about message.embed, click [here](messageembed).
```js
module.exports = {
  botOwners: ["ID1", "ID2", "ID3"],
  authorSettings: {
    // The settings for each user. There is nothing required in here.
  },
  guildSettings: {
    prefix: "!", // Sets the prefix to "!"
    embed: { // Embed settings for message.embed. Everything here is optional.
      color: "#ffffff", // The hex color code for embeds
      footerText: "Made with BananenBase", // The text in the footer.
      time: true, // Show time in the footer of the embed?
      footerImage: "" // The footer image (Needs to be a link)
    }
  }
}