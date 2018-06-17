# Runnen
Als je een bot maakt, moet je die bot ook runnen. Als je de bot wilt runnen met de BananenBase, zorg dan eerst dat je de config main.json goed hebt ingevuld voordat je verder gaat

## Hoe moet het?
### Windows
Het runnen is niet zo moeilijk. Als eerst heb je [NodeJS](https://nodejs.org/en/) nodig. Als je NodeJS hebt, open dan de console (gewoon door CMD in de zoekbalk te typen). Vervolgens kopieëer je deze blok en doe je rechtermuisknop bij de console. Daarna moet je ook nog 1x op enter drukken (dit kan gewoon als die nog bezig is): 
```
npm i -s discord.js
npm i -s readline
npm i -s fs
npm i -s self-reload-json
npm i -s chalk
npm i -s moment
```
Als je dat gedaan hebt, sluit je de console of run je het command `exit` in de console.

Nu ga je naar het mapje waar de bot in staat en druk je 2x op run.bat en je bot zal runnen!

### Mac
Binnenkort komt er een uitleg voor Mac!

### Pterodactyl
[Pterodactyl](https://pterodactyl.io/) is een gaming/bot hosting panel waarop je bots kan maken! Bij deze tutorial moet je een **Windows** pc hebben!

Ga naar een random folder (of je bureaublad) en druk op rechtermuisknop: Nieuw > Nieuwe map maken. Die noem je dan 'node_modules'. Vervolgens ga je via windows verkenner daar dat mapje. Dan druk je vervolgens op de balk waar staat waar je bent op het witte gedeelte. Nu heb je alles automatisch geselecteerd. Je typt daan `cmd` en je drukt op enter. Je kopieëerd dit blok en plakt het vervolgens in de console:
```
npm i -s discord.js
npm i -s readline
npm i -s fs
npm i -s self-reload-json
npm i -s chalk
npm i -s moment
exit
```
Daarna druk je 1x op enter en je moet wachten. Als de cmd dan weg gaat, dan ben je al een stuk verder!

Zorg nu dat je [FileZilla](https://github.com/Paul52Games/BananenBase/wiki/FileZilla) op je computer hebt. Ga naar de SFTP instellingen van je bot. Voor hulp hierover contacteer de systeemadmin. Je vult de SFTP instellingen in bij filezilla en je drukt op 'snelverbind'. Vervolgens zoek je BIJ HET LINKER GEDEELTE naar de map waar je toenet de map 'node_modules' hebt gemaakt. Je upload de HELE MAP op de server! Zorg dat de bestanden worden OVERGESCHREVEN.

Als het klaar is, ga naar het mapje waar de bot staat en upload ALLE bestanden! 

En als dat klaar is, zorg je dat de startup goed staat (vraag voor meer informatie de systeemadmin) en druk je op start! Elke ker als je je bot op je pc update, upload je ALLE bestanden van de bot zelf (niet het node_modules mapje) en herstart je je bot (kill en dan start)!

## Rekening houden
Het kan zijn dat je errors krijgt. Deze errors zijn in het ENGELS. Zorg dus dat je een beetje Engels kan of dat je google translate goed kent xD.

De meeste errors die je krijgt kan je makkelijk oplossen door er goed naar te kijken en aanpassen wat er fout is. Snap je er niets van? Ga dan naar [Issues](https://github.com/Paul52Games/BananenBase/issues) en maak een nieuwe issue aan met support-error in de titel!