De functions. Bijna elke discord.js base/framework heeft ze wel, daarom de BananenBase ook!
Functies zijn stukken code die je meerdere keren kan opvragen. Ook kan je argumenten (waar ik later op in ga) gebruiken!

Dit is een voorbeeld van een functie: 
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
Als eerste heb je de run. Dit is net zoals bij een (process) event en een command zo. Dat wordt er gebeurt als de functie wordt aangeroepen!

Als voorbeeld gaan we de functie 'getInI' maken. Ik js zit een functie ingebouwd met Number(). Dat gaan wij dus veranderen met getInI. Dus dan is het niet zo moeilijk. Als eerst gaan wij de ` = undefined` weghalen achter string. Dat betekend dat wij nu string kunnen gebruiken. Dan halen we `//Functie` weg en zetten wij daar `return Number(string)`. Dus als je `let nummer = client.function.getInI.run(client, data.get(`${message.author.id}.balance`))` doet, en je hebt alles goed staan. staat in de variable nummer het nummer van de balance van de author van het bericht!

Dan verander je de help nog ff, en dan heb je een functie die je kan aanroepen met `client.function.FUNCTIE.run(client)`!