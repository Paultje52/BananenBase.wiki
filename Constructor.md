
To use the banana base, you must call a banana base class constructor (https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Klasses).

Loading the BananenBase package:
```js
const BananenBase = require("bananabase");
```

Next you need to construct Banana Base.

```js
// Requireing the package
const BananenBase = require("bananabase");

// Constructing the base
new BananenBase({
  // Data
});
```


# Options
## Token
The token is required. This is the password for your discord bot. Press [here](token) for more information.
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