# Vision
### Bakgrund och problembeskrivning
Västanfors- Västervåla församling vill ha en mobilapp för lokalbokning, matbokning och
resursbokning.   

Idag finns en redan till stor del fungerande backend. Fokus kommer därför att ligga på att
skapa en webbapp utifrån mobilefirst
tänket samt i andra hand bygga på backenden med
ytterligare funktionalitet. Denna webapp kan man sedan även använda i desktopmiljö.

### Användar- och målgrupper
Det finns två olika kategorier av målgrupper; dels dem som sitter framför en stationär dator
och använder systemet. Exempel på dessa hos kund är: administrativ personal.
Den andra kategorin av målgrupper är de som använder en mobiltelefon för att komma åt
bokningssystemet. Exempel på dessa hos kund är: präster, musiker, skolpersonal,
vaktmästare, förskolepersonal, lokalbokningskunder.
### Marknad
I bokningssystemet kommer det dels finnas resursbokning, lokalbokning och matbokning.
Efter research så har vi inte lyckats hitta ett bokningssystem som mobilapp med samma
möjligheter till bokning.
Marknaden för ett sådant bokningssystem i slutändan är stor då det finns stora möjligheter
att anpassa det efter behov och de potentiella kunderna är många.

### Förarbete
Vi måste undersöka vilken teknik eller vilket ramverk som passar oss bäst. Är det React
native eller Ionic som fungerar bäst för oss? Vi måste även ta reda på vilka specifika krav
som kunden har på applikationen, samt undersöka hur cachemöjligheterna ser ut för React
native respektive Ionic.

### Baskrav/Egenskaper/Features
- En mobilapplikation ska produceras som även går att använda i desktopmiljö.
- Mobilapplikationen ska även fungera offline, då visas de senaste bokningarna som
fanns i telefonen när den var online.
- Det ska gå att skapa bokningstillfällen som omfattar flera underbokningar. Det ska gå
att koppla matbokningar till ett bokningstillfälle. Det ska gå att koppla resursbokningar
till ett bokningstillfälle. Det ska gå att koppla lokalbokningar till ett bokningstillfälle.
Det ska gå att boka resurser.
- Projektet ska vara open source.

### Teknik
Denna applikation ska byggas för android och iOS enheter, samt även fungera i
desktopmiljö.   

Som utgångspunkt har vi tänkt använda oss av React native, kodat i ES2015 för att sedan
kompileras i babel.js. För tester har vi tänkt använda oss av jasmine.js som testframework
och karma.js för körning av tester.
Ifall det visar sig att react native inte passar oss av någon anledning så har vi tänkt att
använda oss av Ionic (version 1) istället men även här koda i ES2015 och kompilera i
babel.js.   

### Utvecklingsprocess och dokumentation
Vår kod sparas publikt på github där den är åtkomlig för alla parter. Som KANBANboard
använder vi trello som vi har bra erfarenheter från sedan tidigare. Vi tillämpar daily scrums
under sena förmiddagar. En iteration sträcker sig från måndag till söndag kväll. Längre
iterationsplaneringsmöten har vi på sena måndagsförmiddagar.
Vid slutet av varje iteration ska vi ha en körbar app färdig för kunden att testa. För varje
iteration levererar vi också testrapporter från våra automatiska tester.
Vi kommer att samla all vår publika dokumentation i projektets github wiki.
Installationsanvisningarna kommer vi dock att publicera i projektets readme.md.