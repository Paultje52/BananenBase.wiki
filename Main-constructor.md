
To use the BananenBase, you must call a BananenBase class constructor (https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Classes).

Loading the BananenBase package:
```js
const BananenBase = require("bananenbase");
```

Next, you need to construct BananenBase.

```js
// Load in the package
const BananenBase = require("bananenbase");

// Constructing the base
let myBot = new BananenBase("TOKEN");
```

## Console.warn
The BananenBase changes the `console.warn` function. It adds a yellow prefix (`[Warn]`) before the message.

## addModule()
After you created your bot, you can add modules. By default, only the [start](/modules/start) module is loaded. Use the `.addModule` function to add a module.<br>
You can click [here](/modules) to see a list of all the modules!

Look at the documentation of the modules to see what each module does and how you can use it.

**Warning:** You can also enable modules from other users. Those modules can be harmful. Only load modules from third-party’s if you’re sure what your doing!!!

You can also add an array of multiple modules. A module can be an object or a string for a module in the BananenBase. 

**Full function:** `myBot.addModule("MODULE", {module: "options"})`

The option parameter needs to be an object. You can also use your config, take a look at the [setConfig](#setconfig) function.

### Example
```js
// Load in the package
const BananenBase = require("bananenbase");

// Constructing the base
let myBot = new BananenBase("TOKEN");

// Adding the "loader" module with a command option.
myBot.addModule("loader", {
  commands: "/commands"
});
```

## setConfig()
You can also set a config for your bot.

The BananenBase uses one option: `prefix`. This needs to be a string. It's the prefix of all your commands. 

You can add an object, named `modules` for module configuration. In this object, make objects, with the name of your module. Within this object, set your options.

The function wants a config object. You can make the object in the same file, or you can load the config with NodeJS's `require`.

### Example
This example has `!!!` as prefix, and for the `loader` module the `command` in the config.
```js
// Load in the package
const BananenBase = require("bananenbase");

// Constructing the base and add the config
let myBot = new BananenBase("TOKEN").setConfig({
  prefix: "!!!",
  modules: {
    loader: {
      command: "/commands"
    }
  }
});
// Or: .setConfig(require("./config.json"));

// Loading the modules
myBot.addModule(["loader"]);
```

## Ready()
When you added all your modules, you have to wait until the bot is ready. This can be with `await` or a callback.

When the BananenBase is ready, your bot isn't online yet! Use the [Start Module](../Module:-Start) to start your bot!

### Example
```js
// Load in the package
const BananenBase = require("bananenbase");

// Constructing the base and add the config
let myBot = new BananenBase("TOKEN");

// When the BananenBase is ready
myBot.ready(() => {
  // TODO: Start your bot!
});
```

# API reference
## Class: BananenBase
### Methods

.set(KEY, Value) > _Sets a key to a value, same as BananenBase.<KEY> = <VALUE>_

.addModule(Module||Array, options: {}) > _Addes one or multiple modules. A module can be a string or a class. Also gives options for that module._

.setConfig(config: {}) > _Addes the config to the BananenBase_

.ready(callback) > _Do something when the BananenBase is ready_

### Variables

token > _You're bot's token_

loading > _If the BananenBase is loading something, boolean_

toConfigure > _An object with the module names that the BananenBase is configuring_

commandChecks > _An array with functions that will be executed when a command is runned_

modules > _An array with all the loaded modules_

config > _An object with the bot's config_