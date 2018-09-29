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
##### basicPermissions
Waarschijnlijk wil je embeds gebruiken in je bot (dit wordt ook al gedaan). Maar het kan zijn dat je bot daar geen permissie voor heeft. Daarom is dit er. In elke command is een permissie stukje. En als je daar dan `BASIC_PERMISSIONS` neerzet, dan wordt dus getest of de bot elke permissie heeft die onder basicPermissions staan.
Ook heb je een stukje voor de user. Hier kan je permissies zetten die een user standaard heeft.

#### levels
Je hebt ook permissie levels in de BananenBase. Je hebt serverlevels en je hebt userlevels.
Bij de serverlevels zet je IDs van servers neer.
Bij userlevels zet je de rollen. De 1e rol (nu `dj`) is level 1. De 2e rol (nu `moderator`) is level 2. En zo gaat het door.
Onthoud dat bij de userlevel er altijd 2 bij komen. Level 4 is de guildowner en level 5 is de botowner.

### Prefix
Een bot heeft altijd een prefix. Als je bijvoorbeeld `!!help` doet bij de [BananenBot](), dan krijg je de help pagina. De prefix is hier `!!` en het command `help`. Dus als je op het plekje `prefix` `-` invult, zal elk command met `-` moeten beginnen, anders werkt het command niet.

### Token
Hier moet je je bot token invullen. **Later komt er meer informatie over!**

### BotOwner
Hier moet je de IDs invullen van de bot owner(s). **Later komt er meer informatie over hoe je een ID krijgt!**
Als je 2 bot owners hebt, vul je dit in: `["ID1", "ID2"]`.

### Igrone
Hier kan je wat mee doen, maar als je verstandig bent, kan je hier het beste niets mee doen.

# Later komt er meer informatie!