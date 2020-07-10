# Start Module
The start module is the **only** module that get's loaded in the BananenBase, if you want it or not.
It adds one function: `BananenBaseClass.start()`. When that function is called, and the BananenBase is ready, the start module starts the Discord Bot with the token. 

It also handles the **Starting** logs, ready- and message event.

You can override the `start` function by making your own module, setting something to `this.BananenBase.start` and loading your module.

As soon as the BananenBase class is constructed, **before** modules are added, the start module is added. This makes it really easy to replace it.