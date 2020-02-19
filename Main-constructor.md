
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

After you created your bot, you can add modules. By default, only the [start](/modules/start) module is loaded. Use the `.addModule` function to add a module.<br>
You can click [here](/modules) to see a list of all the modules!

Look at the documentation of the modules to see what each module does and how you can use it.

**Warning:** You can also enable modules from other users. Those modules can be harmful. So only load modules from third-party’s if you’re sure what your doing!!!