# Post-mortem, lessons learned och professionell sammanfattning 

 

## Händelse och avgränsning 

 

Under vårt penetrationstest så var målmiljön en webbapplikation där vi skulle identifiera säkerhetsbrister och undersöka riskerna som dessa kan innebära. 
Under testet identifierade vi några olika säkerhetsbrister, bland annat broken access control och SQL-injection. Detta gjorde det möjligt för oss att komma åt administrativa funktioner och känslig information. 
Efter att testet var genomfört så fick vi underlag för att göra en post-mortem dokumentation, där kunde vi identifiera att spår från samtliga angreppstyper hade loggats. Däremot så kunde vi inte verifiera om automatiska larm utlöst eller om någon kunde upptäcka angreppen i realtid. 
Då vi satt i grupp så blev min roll främst att skapa dokumentgrunderna, dokumentera, kontrollera fakta och komma med idéer. 
Jag hann aldrig hitta en säkerhetsbrist själv först i gruppen, men jag provade att själv genomföra några av de verifierade angreppstyperna som mina gruppmedlemmar redan gjort, i efterhand. 

 

## Lesson learned 1 

### Observation 

Under penetrationstestet upptäckte vi att det gick att få tillgång till funktioner och information på webbapplikationen som admin har tillgång till utan att vi hade admin behörighet. 

### Orsak 

Webbapplikationen verifierade inte behörigheten tillräckligt på serversidan. 

### Konsekvens 

Konsekvensen blev att vi kunde komma åt känsliga uppgifter och administrativa funktioner som vi inte ska ha tillgång till.  

### Förbättring 

Utvecklingsteamet bör förbättra och implementera behörighetskontroll på serversidans skyddade endpoints och följa minsta privilegium.  

### Uppföljning 

Genomföra nya säkerhetstester efter implementering för att säkerställa att implementationen funkade för att säkra de skyddade endpoints som finns. 

## Lesson learned 2 

### Observation 

Under penetrationstestet så upptäckte vi att webbapplikationen var sårbar för SQL-injektion vilket gjorde att vi kunde kringgå lösenordskontrollen vid inloggning. 

### Orsak 

Användarinmatning hanteras på ett osäkert sätt på serversidan vilket gjorde att den kunde manipulera SQL-logiken. 

### Konsekvens 

Konsekvensen blev att vi fick åtkomst till känslig information och kunde tillsammans med andra säkerhetsbrister också nå en root-skyddad fil. 

### Förbättring 

Utvecklingsteamet bör implementera säker hantering av indata genom parametriserade SQL-frågor så att användarinmatningen behandlas som data utan att ändra SQL-logiken. 

### Uppföljning 

Genomföra nya säkerhetstester efter implementering för att säkerställa att SQL-injektion inte kan användas för att kringgå lösenordskontrollen och komma åt känslig information. 

 

## Lesson learned 3 

### Observation 

Efter genomfört penetrationstest så kunde vi identifiera spår i loggarna från samtliga fem angreppstyper, men vi kunde inte verifiera om automatiska larm aktiverades. 

### Orsak 

Det underlaget vi fick efter penetrationstestet innehöll inte tillräckligt med information om larm eller incidentrespons i realtid. 

### Konsekvens 

Konsekvensen blev att vi inte kunde säkerställa om de genomförda angreppen utlöste larm så de kunde upptäckas och hanteras i realtid.  

### Förbättring 

I framtiden bör säkerhetsansvarig se till att testerna samt underlag också innefattar kontroll av automatiska larm och incidentrespons. 

### Uppföljning 

Genomföra ett nytt penetrationstest där man också kontrollerar om larm utlöstes och vad som utlöstes för att kontrollera om det funkar, är rätt och relevant. Men också kontrollera att det når en människa som då har möjlighet att agera i en situation som inte är simulerad. 

 

# Professionell sammanfattning 

 

Vi genomförde ett penetrationstest på webbapplikationen i syfte att identifiera säkerhetsbrister och undersöka vilka risker dessa kan innebära för organisationen.  

Vi identifierade fem säkerhetsbrister, där vi klassificerade tre av dem som kritiska och två som höga. Vi upptäckte bland annat bristande behörighetskontroller vilket gjorde det möjligt för oss att komma åt administrativa funktioner utan rätt behörighet.  
Vi kunde även fastställa att systemet var sårbart för SQL-injektion, vilket innebär att vi bland annat kunde logga in utan att kunna lösenordet. 

Dessa säkerhetsbrister innebär en risk att obehöriga får tillgång till känslig information och funktioner som de inte ska ha tillgång till. För organisationen skulle det kunna leda till informationsläckage och andra allvarliga säkerhetsincidenter. 

Efter penetrationstestet kontrollerade vi vilka spår som angreppen hade lämnat i systemets loggar. Vi kunde identifiera spår från samtliga fem angreppstyper som vi använde oss av, men kunde däremot inte verifiera om automatiska larm aktiverades eller om angreppen upptäcktes i realtid. Det innebär att organisationens förmåga att upptäcka och hantera intrång behöver undersökas vidare. 

Organisationen bör prioritera att åtgärda de kritiska säkerhetsbristerna, förbättra behörighetskontrollerna och införa säkrare hantering av användarinmatning. Det är också viktigt att kontrollera hur automatiska säkerhetslarm fungerar och om de når ansvarig personal. 

Ledningen behöver ta beslut om vilka resurser som ska prioriteras för säkerhetsförbättringarna. Efter genomförda åtgärder bör nya säkerhetstester utföras för att verifiera att bristerna är åtgärdade på ett lyckat sätt och att säkerhetsövervakningen fungerar som det är tänkt. 

 

 






Kontroll före commit 

[x] Jag har avgränsat vilket intrångsförsök eller vilken incident mitt post- mortem gäller. 

[x] Jag har beskrivit min egen roll i incidentresponsen. 

[x] Jag har formulerat tre tydliga lessons learned. 

[x] Jag skiljer på observation och bakomliggande orsak. 

[x] Jag beskriver konsekvensen av varje lärdom. 

[x] Varje lesson learned leder till en konkret förbättring och uppföljning. 

[x] Den professionella sammanfattningen fokuserar på resultat, risk och betydelse. 

[x] Texten är begriplig utan alla tekniska detaljer från projektet.
