# Events
Een event is een gebeurtenis in discord.js! Je hebt verschillende events, zoals 'ready' of 'message'! Voor alle events kan je hier zien (kijk in de rechter kolom): https://discord.js.org/#/docs/main/stable/class/Client

### Hoe moet ik ze in deze base gebruiken?
Bij deze base heeft elk event een appart mapje! Wij gaan ons tijdens deze tutorial bezig houden met de event 'guildCreate'. Je maakt in het mapje 'events' een bestand aan dat 'guildDelete.js' heet. Dan zet je daarin deze code:
`exports.run = (client, data, config, start, ..args, queue) => {`
  `//Hier de event code`
`}`

`exports.config = {`
  `enable: true`
`}`

Omdat dit een guildCreate is, verander je '..args' met 'guild'. Als je dat gedaan hebt, dan haal je '//Hier de event code' weg. Daar zet je vervolgens de code neer van wat er moet worden uitgevoerd als dat event gebeurt. Wij willen 3 dingen doen: In de console wat informatie geven over de guild waar de bot in is gekomen, een embed aanmaken en die embed versturen naar de guildowner! 

Als eerste doen we de console log: ``console.log(`Ik ben toegevoegd in een guild, namelijk ${guild.name} (${guild.id})! De eigenaar van die guild heet ${guild.owner.tag} (${guild.owner.id})! De guild heeft ${guild.users.size - 1} users en ${guild.channels.size} channels! Ik zit nu in ${client.guilds.size} guilds!`)``

Dan gaan we nu een embed aanmaken en die versturen naar de guild owner! Eerst moeten wij discord requiren! ``const Discord = require("discord.js")``
Daarna kunnen wij de embed maken: ``let embed = new Discord.RichEmbed().setTitle("Bedankt!").setColor("#00ff00").setDescription(`Bedankt dat je mij wilde toevoegen in je server!`)``
Nu hoeven we het alleen nog maar naar de guild owner versturen! ``guild.owner.send(embed)``

En dan heb je het, je event!