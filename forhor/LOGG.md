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
