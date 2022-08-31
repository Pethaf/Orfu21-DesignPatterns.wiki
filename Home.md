Vecka 1 

Koddesign, principer för att skriva bra kod. 

Symptom med tecken på ruttnade kod.

Rigidity - När mjukvara är för svår att ändra.  När en projektledares rädsla för stor för problem med utvecklingen av mjukvaran för att låta utvecklare fixa kritiska problem, då har rigidity slagit in.

Fragility - När en mjukvara är så dåligt byggd att varje gång projektledaren autoriserar en ändring uppstår rädslan för att hela programmet ska krasha.

Immobility - Oförmågan att använda gammal kod från tidigare projekt till ett nytt projekt. Slutar med att man skriver om koden.

Viscosity of design - När man står inför en förändring. När metoderna för att bevara designen är svårare än att implementera metoder som inte bevarar designen definieras designen med hög viskositet.

Viscosity of enviroment - När utvecklingsmiljön är undermålig, ex när det tar väldigt lång tid att kompilera ett projekt.

*Refaktorisering* 

Ändringar i koden som **inte ändrar** funktionalitet, används för att göra koden bättre. 

*SCOUT* 
Lämna alltid koden i bättre skick än du hittade den. 

*DRY - Don't repeat yourself* 

Se till att bryta ut kod som upprepas till ett ställe -> färre ställen att felsöka 

*WET - Write everything twice* 

Bryt ut kod till egna funktioner när den upprepas för tredje gången 

*YAGNI - You ain't going to need it*  
Skriv inte mer kod än vad som behövs just nu. 

*Single responsibility principle* 

En klass, en metod eller en funktion ska inte göra mer än en sak

Kommentarer är inte ersättning för bra variabel- och funktionsnamn

En funktion eller metod ska inte ha mer än en nivå av indentering

*Teknisk skuld*

Vecka 2 

*Design patterns* 
Uppsättning med mallar för att lösa vanligt förekommande problem i programmering. 
Specifika mallar. 

*Singleton*
Kallas också för Highlander Pattern, eftersom det bara kan finnas en. Säkerställer att det bara finns en enda instans av en klass och att den är tillgänglig överallt. 
**Fördelar**
T.ex. Externa system där det är önskvärt att bara skapa en enda anslutning 
Spara data som ska delas av hela applikationen 
**Nackdelar** 
Svår att ersätta i testning 
Skapar täta kopplingar, gör det svårt att bryta ut. 
Singeltons används sällan i modern kod på grund av nackdelarna. 

![1200px-Singleton_UML_class_diagram svg (1)](https://user-images.githubusercontent.com/13156655/187150874-7fd91140-393f-4098-aa61-bcd164577ad2.png)
![structure-en-2x](https://user-images.githubusercontent.com/13156655/187151156-e62e384b-e263-47b1-83c5-34aa87818c11.png) 

*Observer* Används för att designa system där ett varierande antal entiteter behöver lyssna efter och reagera på förändringar i en annan entitet. 
![Observer](https://user-images.githubusercontent.com/13156655/186964686-56f09708-3083-4fe4-84d3-f0335089ae3d.svg) Istället för att alla observatörer ska fråga den observerade efter förändringar så skickar den observerade ut ett meddelande till alla observatörer när någonting förändras. 

C# har inbyggt stöd för observer pattern. Delegates och och events, Eventlistener i javascript 
Push är nästan alltid bättre än pull. 
*Command*


*Proxy*

*Abstract method*

*Builder*

*Model - View - Controller*

*Code Smells* 

Code smells är **indikationer** på att koden är dålig, det kan finnas bra anledningar till att koden faktiskt ser ut som den gör. 

Olika exempel på code smells. 
*Bloaters* 
Klasser, metoder och/eller funktioner som är så stora att de är oöverskådliga. 
Ex på bloaters. 
**Långa metoder** 
Metoder bör inte vara över 10 rader långa. 

*SOLID* Minnesregel för 5 principer för hur mjukvara ska designas. 
1. Single-responsibility 
2. Open/Closed 
3. Liskov Substitution Principle 
4. Interface Segregation Principle 
5. Dependency Inversion Principle