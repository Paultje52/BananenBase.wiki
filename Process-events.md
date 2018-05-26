# Process evens
Process events zijn ongeveer hetzelfde als discord events! 

Er is wel 1 groot verschil: Tijdens het runnen van een nodejs app, maak je bij events gebruik van process events, en bij events van discord zelf maak je gebruik van client events!


Process events en client events bestanden lijken veel op elkaar. Sterker nog: Ik ben zo lui geweest dat ik alles heb ge copy paste xD.

## Het gebruiken
Druk [hier](https://nodejs.org/api/process.html#process_process_events) voor alle process events en meer informatie over process! Hier is de standaard code die je moet gebruiken bij process events: 
```js
exports.run = (client, ...args) => {
  //Hier je process event code
}

exports.config = {
  enable: true
}
```
Ga naar [events](https://github.com/Paul52Games/BananenBase/wiki/Events) voor meer uitleg over hoe je deze tekst gebruikt!