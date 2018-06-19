# Commands
Je hebt verschillende commands. Die commands kan je allemaal indelen in groepen. Wij gaan nu een 'ping' command maken voor de groep 'main'. Je maakt dus in het mapje 'commands' een mapje aan dat 'main' heet. Daarin maak je een bestandje dat 'ping.js' heet! En dan edit je dat bestandje en zet je er deze tekst in:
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

Als eerst gaan we kijken naar de help. Je moet de naam, gebruik, beschrijving, extra commands en categorie invullen. Bij het command dat wij aan het maken zijn, is dat dit:
```js
exports.help = {
  name: "ping",
  usage: "ping",
  description: "Bekijk de reactie snelheid van de bot!",
  category: "Main",
  extraCommands: ["p"]
}
```

En dan alleen nog maar het command zelf!
Hiervoor gebruiken we maar 2 extra regels, namelijk het zetten van een variable en het bericht versturen en bewerken! Dus dit is onze run dan:
```js
exports.run = (client, message, args) => {
  let now = Date.now();
  message.channel.send(":ping_pong:...").then(msg => {msg.edit(`:ping_pong: ${Number(Date.now() - now) - Math.floor(client.ping)}ms + DiscordAPI ${Math.floor(client.ping)}`)});
}
```

Er is ook een config, waarbij je een aantal dingen kan confureren! Je kunt het command aan of uit zetten, de gebruiker- en server permission en of de bot ook in servers moet werken! Dat kan je hier selecteren:
```js
exports.config = {
  enable: true,
  guildPermission: 0,
  userPermission: 0,
  guildOnly: false
}
```
Je kunt bij guild- en user permission alleen getallen van 0 (uit) tot 5 invullen!

Voor de server permission kan je kijken in `bot.js`, onder `client.guildPermission`!

Voor user permission moeten de users een rol hebben. Daarvoor moet je kijken in `guildSettings.js`, en daar zie je dan van regel 7 tot 11 de rollen staan!

 

**En dan heb je een command! Dit command werkt als je `!ping` en `!p` doet (die `!p` staat bij extra commands, daar kan je er nog meer bij toevoegen)! Dit kan je dan doen bij elk command dat je wilt maken!**