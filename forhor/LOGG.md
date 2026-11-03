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
