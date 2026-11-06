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

### Fråga 1: Vilka mönster är inbyggda i C# och .NET i dag?

**Mitt slutsvar:**
- Singleton ersätts av AddSingleton i containern.
- Repository: i DbSet<T> finns metoder från EF för att få ut data, utan att bry sig om vilken databas eller fil datan ligger i.
- Unit of Work: samspelar med Repository och ser via DbContext till att varje förändring samlas ihop och körs som en transaktion. Misslyckas någon bryts transaktionen, eftersom vi inte vill ha halvfärdiga operationer när SaveAsync körs.
- Observer: ett subject skickar ut event till prenumeranter som övervakar subjektet. Subjektet bryr sig inte om vem som lyssnar. Event och IObservable<T> ersätter mönstret.

**Feedback:**
- Namnge det i .NET som gör jobbet: DbSet<T>, DbContext, event. Utan namnen besvaras inte frågan.
- Det är event som gör Observer inbyggt, inte tvärtom.
- Det heter Unit of Work.
- EF Core använder en provider per databas. Det är providern som gör databasen osynlig.

### Fråga 2: Vilka delar av C# gör det enkelt att följa mönster?

**Mitt svar:** Lambdas och Func gör Strategy enklare. Event gör Observer inbyggt i språket.

**Feedback:** Räcker för G. För VG: switch-uttryck och pattern matching kan ersätta State i enkla fall, och interfaces med DI gör Strategy och Factory lätta att byta.

### Fråga 3: Vad handlar creational, structural och behavioural om?

**Mitt första svar:** Creational handlar om hur objekt skapas, till exempel Factory. Structural förklarades med Repository som "hur du skapar fabriken". Behavioural med Observer som en generator som försörjer maskiner med ström.

**Mitt andra svar:** Creational handlar om hur objekt skapas. Structural handlar om hur objekten passar ihop. Behavioural handlar om hur objekten samarbetar under körning. Exemplen var otydliga.

**Feedback:**
- Definitionerna i andra svaret är rätt.
- "Hur du skapar fabriken" är creational igen. Structural handlar om sammansättning.
- "Dör generatorn så dör maskinerna" är ett beroende. I Observer skickar subjektet ett meddelande och varje lyssnare bestämmer själv hur den reagerar.
- Kategorierna är inte steg i en ordning. De svarar på tre olika frågor om samma kod. Adapter finns just för att något redan är byggt utan att passa.

### Sortering av mönster

- Kan förklara: Factory, Builder, Observer, Repository, Unit of Work
- Känner igen: Singleton, Strategy, State, Adapter, Proxy
- Okänt: Abstract Factory, Chain of Responsibility, Command, Composite, Decorator, Facade, Template Method

### Fråga 4: Singleton

**Mitt första svar:** Problemet är att flera ställen har ett beroende till något och kan ändra dess data. Lösningen är att konfigurera en instans och låta andra använda just den.

**Mitt andra svar:** Problemet är något som bara ska finnas en av men som många behöver. Lösningen är privat konstruktor och en instans. I modern .NET sköts det av AddSingleton. Fel när man vill slippa skicka in ett beroende, men den meningen förstod jag inte.

**Mitt slutsvar:** One source of truth. Flera behöver något, men det de behöver ska vara unikt. Ett ordernummer är unikt. Om skapandet av ordernummer låg på flera ställen, och databasen inte stoppar dubbletter, kunde samma nummer skapas två gånger. Gammal lösning: privat konstruktor så att new Settings() inte kan köras, och private set så att värdena inte ändras utifrån på den enda instansen. Modern .NET sköter det med AddSingleton i DI-containern. Fel om man behöver fler av något, eller använder Singleton för att dölja ett beroende så att det inte syns utifrån.

**Feedback:**
- Privat konstruktor hindrar en andra instans. private set hindrar ändringar. Två skydd för två problem.
- Klasserna hämtar inte instansen själva. Containern skickar in den i konstruktorn.
- AddSingleton ersätter den privata konstruktorn och Instance, men inte private set.
- Slutsvaret räcker för G. Ordernumret är ett bra eget exempel.

### Att ta med mig

Säg vad i .NET som gör jobbet, med namn. Och håll isär vad ett skydd faktiskt skyddar mot.
