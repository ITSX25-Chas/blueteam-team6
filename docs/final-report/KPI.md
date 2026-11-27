# KPI:er och säkerhetsmätningar 

## KPI 1 

### Namn 

## Kritiska säkerhetsbrister 

### Syfte och mottagare 

Syftet är att ge beslutsfattare och/eller IT-chef en bild av hur stor del av de identifierade säkerhetsbristerna som är kritiska. Det hjälper organisationen att förstå vilka risker som behöver prioriteras. 

### Definition och beräkning 

Här mäts hur stor del av våra identifierade säkerhetsbrister som klassats som kritiska. 
I vårt penetrationstest identifierade vi fem säkerhetsbrister där tre av dem klassades som kritiska vilket ger oss ett resultat som ser ut såhär: 3/5 x 100 = 60%. (3 säkerhetsbrister delat på totalt 5 fynd x 100 = 60) 

### Datakälla och datakvalitet 

Underlaget kommer från vårt Team 6 penetrationstestrapport.  De tre säkerhetsbristerna som klassades som kritiska var SQL injection, command injection och åtkomsten till en skyddad root-fil. De övriga fynden som klassades som höga var broken access control och exponering av interna personuppgifter. 
 
En begränsning som finns är att detta endast är baserat på de identifierade säkerhetsbristerna och ytterligare säkerhetsbrister och sårbarheter kan finnas. 

### Målvärde eller önskad riktning 

Målet är att minska andelen kritiska säkerhetsbrister och att det senare ska finnas noll kritiska säkerhetsbrister. Man bör ta i beaktning att ett lågt antal eller inget antal kritiska säkerhetsbrister inte automatiskt betyder att det inte finns några säkerhetsbrister alls. 

### Mätfrekvens 

Efter varje genomfört penetrationstest och månadsvis under tiden säkerhetsbristerna åtgärdas. 

### Tolkning och åtgärd vid avvikelse 

Resultatet på 60% är relativt högt, det är inte bra just här då man vill ha ett lågt värde eller ett nollvärde, så man skulle vilja se en minskning till ett lägre värde eller helst ett nollvärde. Skulle det vara så att det utvecklas åt fel håll eller att man inte når målet bör IT-chefen säkerställa att åtgärder planeras och genomförs och sen att det faktiskt kontrolleras på nytt efteråt.  

 

## KPI 2 

### Namn 

### Spårbara angreppstyper 

Syfte och mottagare 

Syftet är att ge IT-chef och säkerhetsansvarig en överblick på hur stor del av angreppstyperna som lämnar spår i loggarna och som sen kan visa hur bra eller dåligt loggningen fungerar. 

### Definition och beräkning 

Här mäts hur många av de dokumenterade angreppstyperna som kunnat kopplas till relevanta händelser i loggarna. I vårt penetrationstest så hade vi fem angreppstyper och fem av dem kunde identifieras i loggen vilket gav oss resultatet: 5/5 x 100 = 100%. (5 loggade angreppstyper delat på totalt 5 angreppstyper x 100 = 100) 

### Datakälla och datakvalitet 

Underlaget kommer från vårt Team 6 penetrationstestrapport där bland annat web.jsonl, db.jsonl och internal.jsonl granskades. 
Där kunde vi se spår av broken access control, SQL injection, command injection, exponering av personuppgifter samt åtkomst till en skyddad root-fil. 
Begränsningen är dock att det inte visar hela händelseförloppet eller om automatiska säkerhetslarm aktiverades och inte heller om angreppen upptäcktes i realtid. 

### Målvärde eller önskad riktning 

Målet är att det ska fortsätta vara 100%. 

### Mätfrekvens 

Efter varje genomfört penetrationstest och gärna kvartalsvis. 

### Tolkning och åtgärd vid avvikelse 

Värdet 100% är bra här, det innebär att alla testade angreppstyper kunde identifieras i loggen. Däremot betyder det inte att angreppen upptäcktes automatiskt eller att det innehöll all information för att förstå ett helt händelseförlopp i loggarna. 
Om värdet sjunker bör ansvarig undersöka vad som inte loggas och varför för att kunna komma fram till en relevant åtgärd för att öka värdet igen. 

 

## KPI 3 

### Namn 

### Bekräftade åtgärdade säkerhetsbrister 

### Syfte och mottagare 

Syftet är att visa hur stor del av säkerhetsbristerna som har åtgärdats där ett omtest har bekräftat att det gjorts på ett lyckat sätt och det hjälper IT-chefen, säkerhetsansvariga och ledningen att följa upp om säkerhetsarbetet faktiskt leder till minskade risker. 

### Definition och beräkning 

Den här mätningen ska visa hur stor del av de genomförda säkerhetsåtgärderna som har bekräftats som lyckade vid omtest. 
I vårt penetrationstest identifierade vi fem säkerhetsbrister där vi rekommenderade hur man skulle kunna förbättra säkerheten. Vi har dock inte fått underlag från ett omtest som kan användas för att beräkna ett faktiskt värde i nuläget, vilket resulterar i att resultatet för närvarande blir: Kan ej fastställas.  
Det ska dock räknas på följande vis: Antal lyckade omtester/ Totalt antal genomförda omtester X 100 =?. 

### Datakälla och datakvalitet 

Underlaget kommer från vårt Team 6 penetrationstestrapport under avsnittet post-mortem. 
Där finns dokumenterade säkerhetsbrister med rekommenderade förbättringar som bland annat övervakning av åtkomst till känsliga interna API:er och misstänkta kommandon och misstänkt admin aktivitet. En begränsning som tidigare nämnts så har vi inte resultat från åtgärder och omtester så därför kan detta inte beräknas korrekt i nuläget. 

### Målvärde eller önskad riktning 

Målet är 100% då det innebär att alla identifierade och åtgärdade säkerhetsbrister har bekräftats som lyckade i ett nytt omtest. 

### Mätfrekvens 

Månadsvis fram tills att samtliga åtgärder är bekräftade och därefter om nya identifierade säkerhetsbrister upptäckts och åtgärdats. 

### Tolkning och åtgärd vid avvikelse 

Ett högt värde visar att en stor del av de genomförda säkerhetsåtgärderna har bekräftats som lyckade vid omtest medan låga värden innebär att det fortfarande finns en del brister som behöver åtgärdas och testas på nytt. 
Om målvärdet inte uppnås bör IT-chef eller säkerhetsansvarig prioritera åtgärder/verifiera åtgärderna eller undersöka eventuella förseningar på det. 

# Samlad ledningsrapportering 

Jag valde dessa tre KPI:er för att dem tillsammans ger en övergripande bild av hur stor del av säkerhetsbristerna som är kritiska, hur bra loggningen fungerar och om de genomförda säkerhetsåtgärderna faktiskt har lyckats. 
Det gör de lättare för IT-chef, säkerhetsansvarig eller ledning/beslutsfattare att förstå säkerhetsläget på ett mindre tekniskt sätt och med konkreta siffror. 
 

Den första KPI:n visar att 60% av våra identifierade säkerhetsbrister klassas som kritiska och bör därför prioriteras att åtgärdas. Däremot bör man också se över säkerhetsbrister som inte klassas som kritiska eftersom en låg procent kritiska säkerhetsbrister inte betyder att de andra säkerhetsbristerna är ofarliga. 
Den andra KPI:n visar att man kunde identifiera spår i loggen från samtliga fem testade angreppstyper vilket gav ett resultat på 100% vilket är bra. Men det betyder däremot inte att det upptäcktes automatiskt eller i realtid. 
Den tredje KPI:n ska visa hur stor del av de genomförda säkerhetsåtgärderna som faktiskt har lyckats, dock så saknas det underlag från omtester för att det ska kunna beräknas ett faktiskt resultat i nuläget. 

Ledningen bör uppmärksamma om andelen kritiska säkerhetsbrister ökar, om färre angreppstyper kan identifieras i loggarna eller om säkerhetsåtgärderna inte fungerar vid nya säkerhetstester. 

 
Detta  kan hjälpa ledningen att fatta beslut om vart resurserna behövs som mest och prioritera vilka säkerhetsbrister som behöver åtgärdas först och om systemövervakningen behöver förbättras. 

Det som begränsar detta är dock att dessa resultat är från en avgränsad testmiljö som inte visar hela den organisatoriska miljön eller systemet. För en bättre helhetsbild behövs mer underlag, fler tester och bredare tillgång till hela den organisatoriska miljön och dess system.  

 





Kontroll före commit 

[x] Jag har definierat tre relevanta KPI:er.  

[x] KPI:erna mäter mer än enbart genomförda aktiviteter.  

[x] Varje KPI har definition, datakälla och mottagare.  

[x] Varje KPI har ett målvärde, gränsvärde eller en önskad riktning.  

[x] Jag har beskrivit hur KPI:erna ska tolkas och följas upp.  

[x] Jag har beskrivit vad en avvikelse bör leda till.  

[x] Min rapportering är begriplig för en icke-teknisk beslutsfattare.  

[x] Jag har beskrivit KPI:ernas begränsningar. 
