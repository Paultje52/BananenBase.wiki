# Alle Voorbeelden
### Commands
```js
const Discord = require("discord.js");
exports.run = async (client) => {
  let data = client.data;
  let config = client.config;
  let message = client.message;
  let args = client.args;
  //Zet hier neer wat er moet gebeuren als het command wordt uitgevoerd!
}
exports.help = {
  name: "NAAM",
  usage: "GEBRUIK",
  description: "BESCHRIJVING",
  category: "MAP",
  extraCommands: ["EXTRA", "COMMANDS"]
}
exports.config = {
  enable: true,
  guildPermission: 0,
  userPermission: 0,
  guildOnly: false
}
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Commands) voor meer informatie van commands!

### Events
```js
exports.run = (client, ...args) => {
  //Hier de event code
}
exports.config = {
  enable: true
}
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Events) voor meer informatie van events!

### Process events
```js
exports.run = (client, ...args) => {
  //Hier de process event code
}
exports.config = {
  enable: true
}
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Process-events) voor meer informatie van process events!

### Database
```js
data.set(`key`, `value`);
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Database) voor meer informatie van de database!

### Functions
```js
exports.run = async (client, string = undefined) => {
  //Functie
}
exports.help = {
  name: "NAAM",
  category: "CATEGORIE"
}
exports.config = {
  enable: true
}
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Functions) voor meer informatie van de functions!

### Configs
```json
{
  "hier": "alle config dingen"
}
```
Druk [hier](https://github.com/Paul52Games/BananenBase/wiki/Configs) voor meer informatie van de configs!