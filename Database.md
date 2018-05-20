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