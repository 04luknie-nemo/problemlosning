# Förhörslogg

En post per förhör. Frågan, mina svar och den viktigaste feedbacken.

## 2026-11-03

### Fråga 1: Påminnelser via SMS, e-post och push

En frisörsalong skickar påminnelser. Kunderna ska kunna välja SMS, e-post eller push, och ägaren vill kanske lägga till WhatsApp senare. Koden är en `if`-kedja som väljer kanal.

**Mitt första svar:** Strategy, varje förslag ska vara varsitt gränssnitt.

**Mitt andra svar:** Signalerna är `if`-kedjan och framtidsplaneringen. En factory väljer kanal. Om appen bara skickar SMS blir det overkill.

**Feedback:**
- Rätt mönster och rätt signaler.
- Ett gemensamt gränssnitt (`IReminderChannel`) och en klass per kanal, inte ett gränssnitt per kanal.
- Factory är inte ett alternativ till Strategy, utan ett par: Strategy är vad som görs, Factory väljer vilken som skapas.
- Observer passar inte, eftersom den är en-till-många. Här väljs en kanal per kund.
- Det alternativ som ska vägas är att behålla `if`-kedjan.

### Fråga 2: PriceCalculator.Instance

En priskalkylator nås via `PriceCalculator.Instance` från 12 klasser och läser rabatter från databasen. Testerna blir svåra.

**Mitt första svar:** Singleton, DI är bättre, dela upp pris och rabatt i separata metoder.

**Mitt andra svar:** Singleton syns på instansen, `AddSingleton` går att använda, DI är overkill när flera steg inte krävs.

**Feedback:**
- Rätt mönster, men det känns igen på den statiska `.Instance`, inte på att rabatterna döljs.
- Problemet och rotorsaken saknades: dolt beroende och att klasserna inte går att testa utan databas.
- Två metoder i samma klass löser inte testproblemet. Rabatterna behöver bli ett eget beroende, till exempel `IDiscountSource`, som skickas in.
- Svaret var för komprimerat för VG. Skriv ut varför i hela meningar.

### Att ta med mig

Jag kan mönstren. Det som skiljer G från VG är att skriva ut motiveringen i hela meningar: mönstret, signalen, alternativet och när det vore fel.

## 2026-11-04

### Fråga 1a: Vad är ett designmönster?

**Mitt första svar:** En beprövad mall för hur man ska gå till väga för att skriva bättre kod.

**Mitt andra svar:** En beprövad mall som, givet att man känner till ett problem, kan lösa problemet.

**Mitt tredje svar:** En beprövad mall för hur objekt och klasser samarbetar för att lösa ett återkommande problem. Olika system har samma behov. Namnet ger ett gemensamt språk: säger jag Factory vet en insatt kollega att objekt ska skapas utan att koden känner till klassen.

**Feedback:**
- "Bättre kod" är för brett. Ett mönster löser ett specifikt, återkommande designproblem.
- Mallen beskriver hur klasser och objekt samarbetar. Den är inte färdig kod.
- Skriv designmönster, inte designsystem. Designsystem är ett annat begrepp.
- Mönstret namnger problemet och lösningen tillsammans.
- Tredje svaret räcker för G med marginal.

### Fråga 1b: Kritik mot designmönster

**Mitt första svar:** Mönstret är bara relevant om problemet finns i projektet. Extra funktionalitet som inte behövs ger klumpig kod.

**Mitt andra svar:** Golden hammer, risk för klumpig kod. Vissa mönster sker i bakgrunden när C# blir modernare. Varje mönster är ett extra lager av komplexitet för nya i projektet. Motargument: problemen finns oavsett uppdrag, så mönstren lönar sig.

**Feedback:**
- Overengineering och YAGNI: bygg inte för behov som inte finns.
- Golden hammer betyder att använda sitt favoritverktyg överallt, inte "gör inte mer än som behövs". Blanda inte ihop det med YAGNI.
- Kritiken om C# är att många mönster täpper till brister i språket och försvinner när språket blir bättre.
- Komplexitet och indirektion för nya läsare är ett starkt tredje skäl.
- Motargumentet ger nyans för VG, men ska handla om igenkänning och gemensamt språk, inte om att läsa databasstruktur.
- Ett skäl per stycke gör svaret lättare att bedöma.

### Att ta med mig

Använd begreppen exakt. Ett rätt begrepp med fel betydelse kostar mer än att skriva förklaringen med egna ord.

## 2026-11-06

### Inbyggda mönster i C# och .NET

Diskuterat: vad i .NET som gör mönstrets jobb i dag. Singleton ersätts av AddSingleton, Repository av DbSet<T>, Unit of Work av DbContext och SaveChanges, Observer av event och IObservable<T>. Lambdas och Func gör Strategy kortare.

Viktigast:
- Namnge det i .NET som gör jobbet. Utan namnen besvaras inte frågan.
- Det är event som gör Observer inbyggt, inte tvärtom.
- EF Core använder en provider per databas, och det är providern som gör databasen osynlig.
- För VG: switch-uttryck kan ersätta State i enkla fall.

Status: klar för G.

### Creational, structural och behavioural

Diskuterat: creational handlar om hur objekt skapas, structural om hur de passar ihop och behavioural om hur de samarbetar under körning. Kategorierna är inte steg i en ordning, utan tre olika frågor om samma kod.

Viktigast:
- Structural handlar om sammansättning, till exempel Adapter, Decorator och Facade, inte om att skapa.
- I Observer skickar subjektet ett meddelande och varje lyssnare bestämmer själv hur den reagerar. Ett rent beroende, där allt dör om källan dör, är inte Observer.
- Adapter finns för att något redan är byggt utan att passa.

Status: klar för G efter andra försöket.

### Sortering av mönster

- Kan förklara: Factory, Builder, Observer, Repository, Unit of Work
- Känner igen: Singleton, Strategy, State, Adapter, Proxy
- Okänt: Abstract Factory, Chain of Responsibility, Command, Composite, Decorator, Facade, Template Method

Gick igenom problem och kod för alla tolv under Känner igen och Okänt, med en webbshop som exempel.

### Singleton

Diskuterat: problemet är något som bara får finnas en av men som många behöver, till exempel en räknare för ordernummer. Klassisk lösning med privat konstruktor och Instance. I modern .NET sköter AddSingleton det, och containern skickar in instansen i konstruktorn. Fel när det egentligen kan finnas flera, eller när Singleton används för att gömma ett beroende.

Viktigast:
- Privat konstruktor hindrar en andra instans. private set hindrar ändringar. Två skydd för två problem.
- AddSingleton ersätter den privata konstruktorn och Instance, men inte private set.
- Att gömma ett beroende betyder att Logger.Instance används i stället för att ta ILogger i konstruktorn. Då syns beroendet inte och går inte att byta i tester.

Status: klar för G efter tredje försöket. Kan flyttas till Kan förklara.

### Strategy: gymmets månadsavgift

Diskuterat: avgiften räknas olika för student, pensionär, vanlig medlem och företag, och ett familjepaket ska läggas till. Signalen är en växande if-kedja där alla fall gör samma sak på olika sätt. Lösningen är ett interface och en klass per variant. Alternativ: behålla switchen, eller flytta priserna till data i appsettings eller en tabell.

Viktigast:
- Ett interface, en klass per variant som implementerar det. Felet med ett interface per variant har återkommit tre gånger.
- Factory väljer strategi när avgiften ska räknas, utifrån medlemstypen som sparats på kontot. Kontot sparar bara typen som data.
- Ett bortvalt alternativ behöver ett skäl, inte bara ett namn.
- VG-nyans: student, pensionär och vanlig skiljer sig bara i ett tal och passar som data. Företag räknar från ett annat pris och är logik. En blandning är möjlig.

Status: G efter andra försöket. För VG saknas skälen till bortvalen.

### Builder: resebyråns paketresor

Diskuterat: en resa har destination och datum, resten är valfritt. Hyrbil kräver körkort, hotell kräver antal nätter, och utflykterna kan vara flera. Signalen är en lång konstruktor där strängar kan byta plats och null och true inte säger något. Valet blev Builder, eftersom reglerna gäller flera fält och resan byggs i steg. Alternativet med namngivna parametrar, required och nullable valdes bort.

Viktigast:
- Svara på fallet, inte allmänt. Första försöket beskrev mönstret men fattade inget beslut.
- Med object initializers körs konstruktorn innan egenskaperna sätts, så den kan inte kontrollera regler mellan fält. Build() kan, eftersom alla värden finns där.
- required sätts på egenskaper, inte på parametrar.
- Skälet till ett bortval ska säga varför, inte bara att det inte räcker.

Status: G efter andra försöket. För VG saknas skälet till bortvalet, när Builder vore overkill och var reglerna kontrolleras.

### Factory: vårdcentralens påminnelser

Diskuterat: påminnelser skickas via sms, e-post eller Kivra, och samma if-kedja som skapar sändaren finns på fyra ställen, i BookingService och ReminderJob. Valet blev en Simple Factory. Factoryn får API-nyckel, SMTP-server och certifikat i sin konstruktor, och Create(kanal) returnerar en INotificationSender. Bortvalt: att flytta if-kedjan till en metod i BookingService, eftersom ReminderJob också behöver den och då skulle bero på en bokningstjänst.

Viktigast:
- Factoryn implementerar inte INotificationSender. Den returnerar en. Interfacet efter kolonet på klassraden betyder att implementera, interfacet före metodnamnet är returtypen.
- Factoryns beroenden kommer via konstruktorn, så att bara factoryn känner till nycklarna.
- Simple Factory följer inte Open/Closed helt: en ny kanal är en ny rad i switchen, men på ett ställe i stället för fyra. Det är en avvägning, inte ett misslyckande.
- Alternativet glider över i mönstret när problemet växer: en delad metod i en egen klass som håller nycklarna är en factory.

Status: G, i mindre steg över två dagar. Nära VG, eftersom bortvalet motiverades och Open/Closed-avvägningen kom från mig själv.

### Observer: webbshopens orderflöde

Diskuterat: OrderService.PlaceOrder anropar mejl, lager, statistik och packning direkt, och bonuspoäng och sms ska läggas till. Valet blev Observer: ordern meddelar att den finns, och varje lyssnare gör sin sak. Bortvalt: direkta anrop, som är lätta att följa vid felsökning men kräver ändringar i PlaceOrder för varje ny funktion. Sparande och lagerminskning ska inte vara lyssnare, eftersom de måste lyckas tillsammans.

Viktigast:
- En klass per lyssnare, inte per händelse. Händelsen är en: en order har lagts.
- Lyssnarna kan injiceras som IEnumerable<IOrderObserver> och registreras i Program.cs.
- Observer gör flödet indirekt och svårare att följa. Det är priset för lös koppling.
- Det som måste lyckas tillsammans hör till Unit of Work, inte till Observer. Lyssnare passar för sidoeffekter som får misslyckas var för sig.
- Kastar en lyssnare stoppar foreach-loopen de övriga. Varje anrop behöver try/catch och loggning.

Status: G, nära VG. Kopplingen till Unit of Work kom från mig själv.

### Att ta med mig

Säg vad i .NET som gör jobbet, med namn. Och håll isär vad ett skydd faktiskt skyddar mot.

## 2026-11-10

### Systemarkitektur kontra systemdesign

Diskuterat: arkitektur är strukturen, med lager och beroenden. Systemdesign är steget upp: hur tjänster, data och infrastruktur hänger ihop så att helheten klarar riktiga användare, med avvägningar som går att motivera.

Viktigast:
- Arkitektur gäller inte bara koden, utan även lager och beroenden mellan projekt.
- Systemdesign omfattar infrastruktur som cache, köer och lastbalansering.
- Begreppen överlappar, och läraren antyder att det inte finns ett exakt svar.

Status: G.

### Var börjar jag läsa i ett befintligt projekt?

Diskuterat: följ en funktion hela vägen, till exempel att lägga en order, från frontend till API och vidare in i backend.

Viktigast: börja med README och hur projektet körs, sedan Program.cs och projektreferenserna, innan flödet följs.

Status: G.

### Veckans fokusområden

Vecka 45 täckte systemperspektiv, god design och code smells, SOLID, designmönster, arkitektur och systemdesign. Att stärka: mönster i kod och att orientera mig bland lösningar.

### Toolbox-rocket: interfaces och everyday-scenarios

Diskuterat: översikten i toolbox-rocket visar att nästan alla mönster bygger på interfaces. Programmera mot ett interface, inte mot en implementation. Builder och Singleton är undantag.

Sex scenarier: 2 av 6 rätt (Strategy och Observer). Rätt svar: 1 Strategy, 2 Decorator, 3 Observer, 4 Adapter, 5 Builder, 6 Dependency Injection.

Viktigast:
- Nyckelorden pekar ut mönstret: varianter av samma sak, runt varje anrop, när något händer, tredjeparts-SDK, många valfria, skapar själv.
- Decorator har samma interface som det den lindar in och lägger till beteende. Adapter byter interface.

Status: Decorator, Adapter och Dependency Injection behöver övas mer.

### Arbetsgången i sju steg: LIA-appen för alla YH-skolor

Diskuterat: stegen användes på LIA-matchningsappen. Krav med inloggning, endpoints för användare, företag och matchningar, och datamodellen User, Workplace och UserWorkplace. Den svåra delen är toppen vid terminsstart, när många matchar samtidigt. Valen blev att cacha företagslistan, att matcha när profilen sparas och att behålla ett API.

Viktigast:
- Lasten ska uppskattas med siffror. Ungefär 20 000 användare, och systemet är läsintensivt.
- Services, repositories och projekt är arkitekturen inne i API:t. Systemdesign ritar de stora delarna: klient, API, databas och cache.
- En avvägning måste säga vad som ges upp. Cachen visar gammal data tills den töms. Matchning vid sparning blir inaktuell när företag läggs till. Ett API kan inte skala matchningen för sig.

Status: G. För VG saknas priset för varje val.

### Begrepp i systemdesign

Diskuterat: alla fjorton begrepp i lärarens tabell förklarades med exempel från LIA-appen. Jag förklarade själv cache, stateless service och horisontell skalning.

Viktigast:
- Cache är en kopia av data som är långsam att hämta. Det svåra är invalidering.
- Stateless betyder att inget sparas i minnet mellan anropen. Det är det som gör horisontell skalning möjlig.
- Horisontell skalning är fler servrar. Vertikal är en större server, som har ett tak.

Status: G på de tre. Övriga begrepp är nya och värda att repetera.

### Repository och Unit of Work: bibliotekets utlåning

Diskuterat: LoanService använder DbContext direkt. Frågan efter en tillgänglig bok finns i tre services, testerna kräver databas, och tre SaveChanges gjorde att en krasch lämnade ett lån utan att boken markerades. Repository löser dupliceringen och testerna, Unit of Work löser kraschen. Lösningen är ett SaveChanges sist och ett IBookRepository med GetAvailableBook. Valet blev ett eget repository, för att kunna testa flödet och hålla dataåtkomsten utanför affärslogiken.

Viktigast:
- Tre SaveChanges var själva buggen. DbContext är redan en Unit of Work, så ett anrop sist räcker.
- Ett eget repository ger testbarhet och samlar frågorna, men kostar ett extra lager.
- Bortvalt ska nämnas uttryckligen: att använda DbSet direkt, som också går att testa med SQLite i minnet.
- Ett generiskt repository som bara skickar vidare till EF Core är ett känt antimönster.
- Overkill när operationerna är få och inte upprepas.

Status: G, nära VG. Kan förklara-listan är nu kontrollerad i sin helhet.
