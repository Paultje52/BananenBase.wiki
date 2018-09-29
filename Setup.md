Natuurlijk moet je de BananenBase goed configureren voordat je hem kunt gebruiken. Je hebt verschillende stappen die je moet ondernemen voordat je kan beginnen.


## Downloaden
Eerst moet je de base downloaden. Het is aangeraden om [git](https://git-scm.com/downloads) te gebruiken, maar je kan de base ook als zip downloaden.


### Zip
1. Ga naar de [home page](https://github.com/Paul52Games/BananenBase) van de BananenBase.
2. Druk op het groene knopje _Clone or download_ rechts.
3. Druk op _Download ZIP_.
4. Wacht totdat het is gedownload.
5. Op het (aanbevolen met [winrar](https://www.winrar.nl/)) en kopieer alles.
6. Plak het ergens in een mapje en ga door naar het kopje **configuratie**!


### Git
**Als git nog niet is geïnstalleerd**
1. Ga naar de [download pagina van git](https://git-scm.com/downloads).
2. Download en open git voor jouw systeem.
3. Volg de instructies op het scherm zodat git is geïnstalleerd.

**Als je git al hebt geïnstalleerd _of_ nadat je git hebt geïnstalleerd**
1. Maak een mapje
2. Druk rechtermuisknop als je het mapje hebt geopend
3. Druk op _Git bash here_
4. Kopieer dit en voer het uit in de git bash: `https://github.com/Paul52Games/BananenBase.git`
5. Wacht en ga dan door naar het kopje **configuratie**!

## Configuratie
### config.js
We beginnen met de config. Zoals je waarschijnlijk hebt gezien, is er geen config in de base, en als je de base probeert te runnen, krijg je de error dat er geen config is. De config staat niet bij de code ivm veiligheidredenen.
Maak een bestandje in de home dir (waar ook de file `bot.js` staat) genaamd `config.js`. Zet dit vervolgens in die file: 
```js
module.exports = {
   commandConfig: { // De commandconfiguratie
     basicPermissions: { // De basic permissies die de bot of de user moet hebben voor een command.
       me: ["READ_MESSAGES", "SEND_MESSAGES", "EMBED_LINKS", "ATTACH_FILES", "EXTERNAL_EMOJIS"],
       user: ["READ_MESSAGES", "SEND_MESSAGES"]
     },
     levels: { // De levels van een command
       server: [ // De server levels
         {level: ["425643727953068042", "352777899738267649"]},
         {level: ["425643727953068042"]}
       ],
       user: [ // De userlevels
         "dj",
         "moderator",
         "admin"
       ]
     }
   },
   prefix: "PREFIX", // De prefix
   token: "TOKEN", // De token van de bot
   botOwner: ["JE DISCORD ID"], // De botowner
   igrone: { // Wat moet er worden genegeerd?
     pm: true,
     bot: true
   }
}
```
We beginnen bovenaan en we gaan naar onder.
#### commandConfig
##### hi