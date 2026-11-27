# Individuell slutrapport 

# Namn: Joline Strömberg Projekt/team: Team 6 Datum: 2026-11-20 

 

## 1. Professionell sammanfattning 

Vi genomförde ett penetrationstest på webbapplikationen i syfte att identifiera säkerhetsbrister och undersöka vilka risker dessa kan innebära för organisationen.  

Vi identifierade fem säkerhetsbrister, där vi klassificerade tre av dem som kritiska och två som höga. Vi upptäckte bland annat bristande behörighetskontroller vilket gjorde det möjligt för oss att komma åt administrativa funktioner utan rätt behörighet.  
Vi kunde även fastställa att systemet var sårbart för SQL-injektion, vilket innebär att vi bland annat kunde logga in utan att kunna lösenordet. 

Dessa säkerhetsbrister innebär en risk att obehöriga får tillgång till känslig information och funktioner som de inte ska ha tillgång till. För organisationen skulle det kunna leda till informationsläckage och andra allvarliga säkerhetsincidenter. 

Efter penetrationstestet kontrollerade vi vilka spår som angreppen hade lämnat i systemets loggar. Vi kunde identifiera spår från samtliga fem angreppstyper som vi använde oss av, men kunde däremot inte verifiera om automatiska larm aktiverades eller om angreppen upptäcktes i realtid. Det innebär att organisationens förmåga att upptäcka och hantera intrång behöver undersökas vidare. 

Jag tog fram tre KPI:er för att kunna följa upp andelen kritiska säkerhetsbrister, spårbarheten på angrepp och hur bra genomförda säkerhetsåtgärder fungerar. 
De visar att 60% av våra fynd klassas som kritiska, att det finns loggspår från samtliga fem angreppstyper men också att det inte fanns tillräckligt med underlag för att beräkna hur bra de genomförda säkerhetsåtgärderna fungerar. 

Organisationen bör prioritera att åtgärda de kritiska säkerhetsbristerna, förbättra behörighetskontrollerna och införa säkrare hantering av användarinmatning. Det är också viktigt att kontrollera hur automatiska säkerhetslarm fungerar och om de når ansvarig personal. 

Ledningen behöver ta beslut om vilka resurser som ska prioriteras för säkerhetsförbättringarna. Efter genomförda åtgärder bör nya säkerhetstester utföras för att verifiera att bristerna är åtgärdade på ett lyckat sätt och att säkerhetsövervakningen fungerar som det är tänkt. 

 

## 2. Kontext och avgränsning 

Syftet med vårt projekt var att undersöka säkerheten i en webbapplikation genom penetrationstestning och logganalys. Vi skulle identifiera säkerhetsbrister, undersöka vilka risker de kunde innebära och dokumentera resultaten för att kunna föreslå säkerhetsförbättringar. 

Målmiljön var en webbapplikation i en kontrollerad testmiljö där vi bland annat undersökte inloggning, behörighetskontroller, administrativa funktioner och hantering av användarinmatning. 

En avgränsning var att testerna endast omfattade den tilldelade avgränsade målmiljön och genomfördes enligt ett Rules of Engagement. 

Underlaget vi använde var våra dokumenterade säkerhetsfynd, resultaten från penetrationstestet och de loggar vi analyserade för att undersöka vilka spår angreppen hade lämnat. Vi använde även stöd av ramverken MITRE ATT&CK och CWE för att analysera och klassificera våra identifierade säkerhetsfynd. 

 

## 3. Mitt individuella bidrag 

Under projektet arbetade vi mycket tillsammans i Team 6 och hjälptes åt med både Red Team och Blue Team arbetet där någon oftast delade sin skärm och visade medan vi andra följde med i processen, eller som jag själv med fördel av två skärmar, kunde delta praktiskt samtidigt. 

Mitt största bidrag var att besluta om och skapa dokumentstrukturen, delvis dokumentera säkerhetsfynden, sammanställa allt och kontrollera fakta. Jag bidrog även med idéer och deltog i diskussionerna. 

Under penetrationstesten så hann mina teammedlemmar identifiera alla säkerhetsbristerna innan jag själv lyckades göra det. Jag provade däremot att återskapa några av de verifierade angreppen i efterhand för att få en bättre förståelse för hur sårbarheterna såg ut och hur angreppen fungerade rent praktiskt. 

Jag bidrog också till diskussioner kring MITRE ATT&CK- och CWE-klassificeringar. Där sökte jag information för att hitta rätt klassificeringar eller kontrollera fakta när vi bollat något med AI. 

Eftersom mycket av arbetet genomfördes tillsammans så är det svårt att identifiera exakt vilka delar av dokumentationen som är mina, men en del av det kan delvis styrkas av dokumenthistorik och vårt teams chatt. Det som går att identifiera är granskning och godkännande av PR i Github.  

 

 

## 4. Viktigaste projektresultat och evidens 

## Bristande behörighetskontroll  

### Resultat  

Webbapplikationen hade bristande behörighetskontroller. Det gjorde det möjligt för oss att komma åt administrativa funktioner utan att ha rätt behörighet för det. 

### Evidens 

Fyndet finns dokumenterat i red team team 6 dokumentet under sektionen Broken Access Control med en beskrivning och skärmbilder.  

### Verksamhets- och säkerhetsbetydelse 

Konsekvensen kan bli att de administrativa funktionerna missbrukas eller att det kan leda till informationsläckage. 

### Rekommendation 

Utvecklingsteamet bör förbättra behörighetskontrollerna genom att implementera serverbaserad behörighetskontroll. Detta bör prioriteras att åtgärdas snarast. 

## Kritiska säkerhetsbrister  

### Resultat  

Webbapplikationen hade en SQL-injektionssårbarhet som gjorde det möjligt för oss att kringgå lösenordskontrollen när man ska logga in. 
Den hade också en kommandoinjektionssårbarhet vilket gjorde det möjligt att köra operativsystemskommandon i det administrativa verktyget och som i sin tur gjorde det möjligt att läsa en root-skyddad fil. 

### Evidens 

Fyndet finns dokumenterat i Redteam Team 6 dokumentet under sektionen fynd 2, fynd 3 och fynd 5 med beskrivningar och skärmbilder.  

### Verksamhets- och säkerhetsbetydelse 

Det innebär att obehöriga kan få åtkomst till skyddade delar i webbapplikationen utan rätt behörighet. Det skulle också kunna innebära en risk att obehöriga får tag i känslig information eller manipulerar känslig information.   

### Rekommendation 

Utvecklingsteamet bör med högsta prioritet införa säkrare hantering av användarinmatning genom parameteriserade SQL-frågor, implementera minsta privilegium och serverbaserad kontroll av rättigheter, därefter verifiera att det har åtgärdats. 

 

## 5. KPI:er och ledningsrapportering 

Jag valde tre KPI:er som handlar om kritiska säkerhetsbrister, spårbara angreppstyper och bekräftade åtgärdade säkerhetsbrister. Däremot bygger dessa resultat på en avgränsad målmiljö och visar inte hela organisationens säkerhetsläge. 

Den första KPI:n visar hur stor andel av de identifierade säkerhetsbrister klassificerades som kritiska, vilket här blev 60%. Det hjälper ledningen att förstå med konkreta siffror hur stor andel av de identifierade bristerna som är kritiska och kan ge underlag för vilka brister som behöver prioriteras. Däremot innebär inte en låg andel automatiskt att systemet är säkert, bara att andelen är som är kritiska är låga, andra säkerhetsbrister kan fortfarande finnas. 

Den andra KPI:n visar att vi kunde identifiera spår i loggarna från samtliga fem angreppstyper som testades, vilket gav ett resultat på 100 %. Det visar att man kunde se spår från samtliga angreppstyper i efterhand, dock hade vi inte tillräckligt med underlag för att veta om de upptäcktes automatiskt eller i realtid. Det kan ge ledningen underlag för beslut om åtgärder för förbättrad detektering. 

Den tredje KPI:n ska mäta hur stor andel av de genomförda och omtestade säkerhetsåtgärderna som har bekräftats som lyckade. Eftersom vi saknar underlag från omtester kan inget faktiskt resultat fastställas just nu. Men tanken är att det ska ge ledningen underlag för att bedöma om organisationens säkerhetsarbete ger resultat. 
 

Sammanlagt hjälper konkreta mätvärden ledning och beslutsfattare att förstå, prioritera och fatta beslut utan att kunna alla tekniska detaljer. 

 

 

## 6. Incidentrespons, post-mortem och förbättringsarbete 

Teamet genomförde ett penetrationstest mot en webbapplikation i en kontrollerad testmiljö. 

Efter det genomförda penetrationstestet så kunde vi identifiera spår från samtliga fem angreppstyper i loggarna i efterhand. Däremot saknade vi underlag för att avgöra om angreppen hade upptäckts automatiskt eller i realtid. Vi kunde inte heller verifiera om någon aktiv incidentrespons hade genomförts. 

En av lärdomarna var att bristande behörighetskontroller gjorde det möjligt att komma åt administrativa funktioner utan rätt behörighet. Detta kan innebära risk för obehörig åtkomst till känslig information eller missbruk av administrativa funktioner. För att minska risken bör behörighetskontrollerna förbättras på serversidan. 

En annan lärdom var att osäker hantering av användarinmatning möjliggjorde SQL-injektion, vilket gjorde att vi kunde kringgå lösenordskontrollen vid inloggning. Detta bör åtgärdas genom parameteriserade SQL-frågor. 

Den tredje lärdomen var att spårbarhet i loggar inte automatiskt innebär att säkerhetsincidenter upptäcks och hanteras i realtid. Organisationen bör därför kontrollera att automatiska larm fungerar och att det finns rutiner för att hantera dem. 

Förbättringarna bör följas upp genom nya säkerhetstester. Dessa ska verifiera att säkerhetsbristerna har åtgärdats och att relevanta säkerhetslarm aktiveras och når ansvarig personal. Organisationen bör dokumentera och spara resultaten för att kunna använda dem vid framtida uppföljningar. 

Organisationen bör bli bättre på att samla in och spara underlag samt köra säkerhetstester innan något nytt går ut i produktion. 

 

 

## 7. AI i säkerhetsarbetet 

Jag använde främst chatGPT. Jag frågade om tips och dokumentmallar, jag bad den förklara sådant jag kanske inte förstod helt och bad den snygga till texter. Jag använde den också som bollplank. 

### Konkreta användningsfall 

ChatGPT hjälpte till att skapa dokumentmallen för red team rapporten. Syftet var att skapa en snygg och strukturerad rapport men också en utgångspunkt för oss att arbeta från.  

### När AI var lämpligt 

Vid skapande av dokumentmallen tillförde den värde genom att ge oss en utgångspunkt på hur det kunde se ut. Det är lämpligt då det för det var enkelt att själv kontrollera om man vart nöjd med mallen. Det var nyttigt att spara tid på att inte behöva sitta och krångla med layouten. 

### När AI var olämpligt eller otillräckligt 

AI var otillräcklig på egen hand när man frågade om en klassificering på en sårbarhet, eftersom den inte har all information gällande vårt fall så som vi hade. 

### Verifiering och mänsklig kontroll 

När jag ställde en fråga om MITRE ATT&CK så kontrollerade jag faktan på MITRE ATT&CKs egen hemsida. 

### Risker och professionella gränser 

Risken är att man får felaktig information om man inte är källkritisk, för AI kan vara väldigt duktig på att låta trovärdig. När man använder AI kan man inte förlita sig blint det den spottar ut, får du ut en kod du inte förstår, undersök vad den gör själv innan du kastar in den i systemet. Ska man be om råd eller be den förklara något så kan det vara lätt att kasta in känslig information. Se till att du förstår vad det är du kastar in, annars kan det snabbt bli informationsläckage. 

## Professionell slutsats 

Jag tycker att AI är ett väldigt användbart hjälpmedel inom cybersäkerhet, men det är viktigt att förstå både möjligheter och begränsningar. Jag använder AI som ett bollplank, för att få saker förklarade och för att skapa dokumentation. Det har hjälpt mig att komma vidare i arbetet när jag inte riktigt vetat hur jag ska börja eller behövt förstå något bättre. Utanför skolans arbete så jag också använt AI för att koda små egna projekt eller felsöka när min dator krånglat. Vid felsökning av datorn har den kunnat komma med potentiella problem som jag sen har kunnat googla runt efter och göra mer efterforskning på.  

I en framtida yrkesroll skulle jag nog fortsätta använda AI på liknande sätt. Jag kan tycka att det är lämpligt för arbetsuppgifter där resultatet man får är enkelt att kontrollera själv, som exempelvis att skapa dokumentmallar, förbättra formuleringar eller få förslag på hur saker kan struktureras. Det sparar oftast mycket tid som istället kan användas till andra lite mer krävande arbetsuppgifter. 

Jag skulle dock vara betydligt mer försiktig med att använda AI för tekniska analyser och säkerhetsbedömningar. Som under vårt projekt använde vi bland annat AI för att diskutera MITRE ATT&CK-klassificeringar där vi kanske inte alltid höll med AI:n. Det är ett exempel på hur viktigt det är att kontrollera informationen man får, eftersom AI inte alltid känner till alla omständigheter kring ett specifikt säkerhetsfynd. Det kan låta rimligt men om man kontrollerar det själv så kanske man inte håller med, det är dumt att skriva en hel säkerhetsrapport med felaktiga uppgifter. 

Jag skulle också vara försiktig med att använda AI-genererad kod eller kommandon i ett system utan att först förstå vad de gör. Även om koden fungerar så kan den innehålla säkerhetsbrister eller orsaka andra problem. Det kan ge stora konsekvenser i en produktionsmiljö, eller privat för den delen. Jag skulle fortsätta se till att jag förstår koden och kommandona innan jag använder dem. 

En annan viktig princip för mig är att skydda känslig information. Inom cybersäkerhet så jobbar man ofta med exempelvis loggar, personuppgifter, interna system och säkerhetskonfigurationer. Jag vill vara noggrann med att inte dela det med AI och undersöka vad jag kastar in, så sådan information inte följer med.  

Arbetar man med AI på en arbetsplats så är det också viktigt enligt mig att man gör det utefter deras riktlinjer och att man är öppen med när och hur AI har använts i arbetet. 

Kort och gott så skulle jag använda AI som stöd, bättre förståelse och effektivisering. Men med en källkritisk och undersökande anda, vara försiktig med vad jag lämnar ut, vara transparant och följa riktlinjer. Den får aldrig ersätta mitt eget kritiska tänkande. 

## 8. Prioriterade rekommendationer 

### 1. Åtgärda kritiska säkerhetsbrister 

Vad: Åtgärda de kritiska sårbarheterna, SQL-injektion först, sen kommandoinjektion och då blir det automatiskt svårare att komma åt skyddade serverfiler. 

Varför: Tre av de fem identifierade säkerhetsbristerna klassificerades som kritiska. Dessa kan innebära allvarliga risker för obehörig åtkomst till system och känslig information, speciellt tillsammans. 

Prioritet: Kritisk och bör åtgärdas först. 

Ansvarig: Utvecklingsteamet. 

### 2. Förbättra behörighetskontrollerna 

Vad: Implementera och förbättra behörighetskontroller på serversidan. 

Varför: Penetrationstestet visade att det var möjligt att komma åt administrativa funktioner utan rätt behörighet. Det innebär risk för att obehöriga kommer åt känslig information eller missbrukar skyddad funktion. 

Prioritet: Hög och bör åtgärdas snarast. 

Ansvarig: Utvecklingsteamet. 

### 3. Inför återkommande säkerhetstester och dokumenterade omtester 

Vad: Genomföra säkerhetstester innan nya funktioner når produktion och verifiera att tidigare identifierade säkerhetsbrister har åtgärdats. 

Varför: Vi saknade underlag för att avgöra hur många säkerhetsbrister som hade åtgärdats framgångsrikt. Återkommande tester och omtester gör det möjligt att följa upp säkerhetsarbetet och minska risken att kända sårbarheter finns kvar. 

Prioritet: Hög och bör göras när de andra två är åtgärdade. 

Ansvarig: Utvecklingsteamet tillsammans med säkerhetsansvarig. 

 

## 9. Individuell reflektion 

### Vad kan jag nu som jag inte kunde när kursen började? 

Jag har lärt mig att se hur flera sårbarheter kan hänga ihop och bli en hel attackkedja. 
Som under penetrationstestet så kunde exempelvis bristande behörighetskontroll ge åtkomst till administrativa funktioner där man kunde använda kommandoinjektion. Två separata sårbarheter men blir en kedja tillsammans. 

### Vilket moment har förändrat mitt sätt att arbeta med cybersäkerhet mest? 

Dokumentation, av två anledningar: 

Att det är så mycket enklare att arbeta under en längre period om allt dokumenteras ordentligt, både som underlag till en eventuell rapport eller som stöd för att komma ihåg vad man har gjort och/eller behöver göra mer. 

Att få eller ge ordentlig/mer dokumentation gör det lättare att arbeta för både mig och andra. 

### Vad skulle jag göra annorlunda om projektet började idag? 

Samma sak här, dokumentation. Jag skulle ha bett om mer dokumentation när jag kände att det behövdes. 
Men också att dokumentera bättre själv, jag upplevde att vår dokumentation i teamet inte var tillräcklig, vilket resulterade i lite sämre rapportering än vad det hade kunnat bli. Vi borde ha haft ett gemensamt dokument där vi löpande skrev vem som gjort vad och när, så det hade jag gjort annorlunda om projektet började idag. Det hade dessutom gjort det lättare att konkret identifiera eget bidrag. 

### Vad tar jag med mig till LIA och min framtida yrkesroll? 

Till framtiden inför både LIA och i yrkeslivet så tar jag med mig hur viktigt det är att kunna kommunicera till ledningen och andra icke tekniska personer på ett sätt så att de kan förstå utan att sätta sig in tekniskt, så att de kan prioritera och få en överblick av säkerhetsläget. Trots att jag tycker det är lite svårt, jag får bara öva och bli bättre på det.  

Jag vill också ta med mig att jag behöver förbättra en del saker inom dokumentation. Som tidigare nämnt, under projektets gång insåg jag hur stor skillnad det gör att ha tillgång till dokumentation, både för min egen del och andras. Jag vill vara noggrann med att dokumentera vad jag gör, när jag gjort det, varför och resultatet. Det gör det enklare att komma ihåg detaljer, följa upp och skriva bättre rapporter men det gör det också lättare om någon tar över arbetet efter mig. Jag tar också med mig att bli bättre på att efterfråga mer information eller underlag när jag känner att något saknas eller är oklart. 

Jag vill också ta med mig att jag alltid kommer stöta på massa nya saker och så länge jag är villig att vara nyfiken och lära mig det så är det okej att inte kunna allt. 

Jag kommer också ta med mig att olika säkerhetsbrister kan hänga ihop och bilda en attackkedja. Under vårt penetrationstest såg vi exempelvis hur bristande behörighetskontroller kunde ge åtkomst till administrativa funktioner där det sedan gick att utnyttja en kommandoinjektion. Jag kan inte alltid bedöma en sårbarhet ensam utan också fundera på hur det kan leda till andra säkerhetsincidenter om flera olika sårbarheter kombineras. 
Jag har också blivit mer medveten om att en sårbarhet kan ha flera konsekvenser och att det inte betyder att alla konsekvenser är relevanta i just det enskilda fallet, utan jag måste skilja på vad som faktiskt gick att göra under penetrationstestet och vad som kanske skulle kunna gå att göra. 

## 10. Källor och referenser 

[Redteam-rapport](Redteam%20team%206%20Joline.pdf)

[Blueteam-rapport](Blueteam%20team.pdf)

Föreläsningar  

Råd från klasskamrater eller utbildare 

https://attack.mitre.org/ 

https://cwe.mitre.org/ 

https://www.praetorian.com/security-101/cybersecurity-metrics-and-kpis/ 

https://governancedocs.com/cybersecurity-metrics/ 

https://governancedocs.com/cybersecurity-kri-vs-kpi/ 

https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html 

https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/ 

 

 

Slutkontroll 

[x] Jag har tydligt beskrivit mitt eget bidrag och länkat till relevant underlag. 

[x] Mina viktigaste resultat stöds av evidens och källor. 

[x] Mina KPI:er är anpassade för en icke-teknisk beslutsfattare. 

[x] Mitt post-mortem leder till konkreta förbättringar och uppföljning. 

[x] Jag har beskrivit konkret AI-användning och självständigt värderat när AI är lämpligt eller olämpligt. 

[x] Jag har beskrivit hur AI-genererade resultat verifierades. 

[x] Mina rekommendationer följer av analysen och är prioriterade. 

[x] Den professionella sammanfattningen fungerar fristående. 

[x] Min individuella reflektion innehåller konkreta exempel. 

[x] Källor, länkar och referenser fungerar. 

[x] Inga lösenord, tokens, API-nycklar, personuppgifter eller andra skyddsvärda uppgifter finns i repositoryt. 

[x] Alla ändringar är committade och pushade till GitHub 
