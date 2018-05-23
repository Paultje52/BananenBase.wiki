# Commands
Je hebt verschillende commands. Die commands kan je allemaal indelen in groepen. Wij gaan nu een 'ping' command maken voor de groep 'main'. Je maakt dus in het mapje 'commands' een mapje aan dat 'main' heet. Daarin maak je een bestandje dat 'ping.js' heet! En dan edit je dat bestandje en zet je er deze tekst in:
```js
exports.run = (client, message, args) => {
  let data = client.data;
  let config = client.config;
  //Zet hier neer wat er moet gebeuren als het command wordt uitgevoerd!
}
exports.help = {
  name: "NAAM",
  usage: "GEBRUIK",
  description: "BESCHRIJVING",
  category: "CATEGORIE"
}
```

Als eerst gaan we kijken naar de help. Je moet de naam, gebruik, beschrijving en categorie invullen. Bij het command dat wij aan het maken zijn, is dat dit:
```js
exports.help = {
  name: "ping",
  usage: "ping",
  description: "Bekijk de reactie snelheid van de bot!",
  category: "Main"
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
En dan heb je een command! Dit kan je dan doen bij elk command dat je wilt maken!