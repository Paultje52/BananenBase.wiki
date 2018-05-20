# Database
Als database wordt er gebruik gemaakt van een custom module genaamt 'data'. Hierbij kan je een json database managen! 

## Keys
Je kunt gebruiken van de volgende dingen:
``data.sey(`KEY`, `VALUE`)``
``data.get(`KEY`)``
``data.delete(`KEY`)``

## key en value
### Key
Een key is een soort path naar waar jij dingen wilt opslaan.
Bij de guildconfig doen wij het bijvoorbeeld zo met de prefix:
```js
data.set(`${message.guild.id}.prefix`, `!`);
```
Met punten kun je dus een path opgeven! Dus als je dit doet:
```js
data.set(`dit.is.een`, `test`);
```
Dan krijg je dit in de 'data.json'
```json
"dit": {
    "is": {
        "een": "test"
    }
}
```

### Value
Een value is iets waar een key naar wordt gezet! 
Als je dit doet:
```js
data.set(`key`, `value`);
```
Dan zet je de key 'key' naar 'value'.
En als je dan dit doet:
```js
data.get(`key`);
```
Dan krijg je dit: 'value'

## Delete
De naam zegt al genoeg. Je kunt ook keys verwijderen. Dit wordt er bijvoorbeeld bij de BananenBot gedaan als je de BananenBot uit je server kickt.

## Hoe kan je het gebruiken in deze base/framework?
### Bekijken
Dat is niet zo moeilijk! Als je naar het bestandje 'guildSettings.js' gaat, dan zie je daar dit:
```js
exports.run = (config, data, message) => {
  if (!data.get(`${message.guild.id}.prefix`)) data.set(`${message.guild.id}.prefix`, `!`);
}
```
We gaan ons nu focussen op dit stukje: `if (!data.get(`${message.guild.id}.prefix`)) data.set(`${message.guild.id}.prefix`, `!`)`

Wat er gebeurt is heel simpel: Eerst gaat de bot kijken of die van de guildID de prefix kan krijgen. Als dat niet zo is, dan zet die de prefix. Als dat wel zoe is, dan gaat die gewoon door zonder iets te doen!

Dit is zo geregeld zodat je altijd extra settings kan toevoegen zonder problemen!
### Toevoegen
Als je weet hoe het werkt, gaan we nu een key toevoegen, namelijk 'test'! Dan pak je het voorbeeld van prefix, en dan verander je elke 'prefix' die er staat naar 'test'. En de '!' die er staat kan je aanpassen naar welke key jij op 'test' wilt hebben, dus het is eigenlijk niet zo moeilijk!