# Projekt: Transportfabrik

Plan för ett eget C#-projekt där jag tillämpar designmönster och SOLID. Koden bor i ett eget repo. Här finns planen, diskussionen och kopplingen till kursen.

## Idé

En fabrik ligger i mitten. Fyra grenar går ut: väg, järnväg, luft och sjö. Varje gren har en terminal (lastkaj, station, flygplats, hamn) som skapar sitt transportmedel och skickar ut gods längs grenen. Konsolen visar varje tick vad som produceras och var transporterna är.

Först konsol som UI. Sedan 2D-visualisering i Godot. Hela lösningen kör .NET 10 och C# 14.

Kod och issues: [04luknie-nemo/Transportfactory](https://github.com/04luknie-nemo/Transportfactory). Fokus ligger på logiken, inte på grafiken.

## Regel för mönster

Målet är att baka in de 16 mönster läraren listat för kursen. Varje mönster ska ändå motiveras av ett problem som finns i fabriken: "Vilket problem löser mönstret, och har jag det problemet?" Om ett mönster inte passar naturligt skriver jag varför i `BESLUT.md`, och det är lika värdefullt som att använda det.

Mönster utanför lärarens lista, till exempel Iterator, Mediator, Memento och Visitor, är inte i fokus.

Två mönster på listan kommer inte från Gang of Four: Simple Factory är ett vanligt idiom, och Repository och Unit of Work kommer från Martin Fowlers bok om arkitektur för företagsapplikationer.

För varje mönster skriver jag i `BESLUT.md`:

1. Problemet och signalen som pekar mot mönstret.
2. Ett alternativ jag valde bort, och varför.
3. När mönstret vore overkill eller fel.

Fel jag jagar dokumenteras i `FELSOKNING.md` med stegen Förstå, Bryt ner, Hypotes, Pröva, Omvärdera.

## Teknisk struktur

| Projekt | Innehåll |
|---|---|
| `Fabrik.Core` | All logik. Klassbibliotek, `net10.0`. Ingen `Console`, inget filsystem och inget Godot här. |
| `Fabrik.Konsol` | Konsolprogrammet. Visar simuleringen och tar emot kommandon. |
| `Fabrik.Tester` | xUnit-tester mot Core. |

Fördelning: jag skriver Core och konsolen. AI-assistenten förklarar, förhör och granskar. Godot-delen byggs av AI-assistenten när Core är klar, och den läser bara från Core.

## Kandidater per mönster

Idéer, inte krav. Varje rad prövas mot regeln ovan.

### Creational

| Mönster | Kandidat i fabriken |
|---|---|
| Simple Factory | `TransportFabrik.Skapa(typ)` med en switch. Startpunkten. |
| Factory Method | Terminalerna skapar var sitt transportmedel. |
| Builder | Tåg med lok och olika vagnar. Order med många valfria fält. |
| Abstract Factory | Jorden och Mars som familjer av transporter som hör ihop. |
| Singleton | Frestelsen: en global `Simulering.Instance`. Väg mot DI. |

### Structural

| Mönster | Kandidat i fabriken |
|---|---|
| Composite | Godset: container, pall, låda. Vikt räknas rekursivt. |
| Decorator | Tillval på en transport: kylning, försäkring, GPS. |
| Proxy | Cachande proxy framför en dyr ruttberäkning. |
| Adapter | En underleverantör med eget API görs om till en `ITransport`. |
| Repository och Unit of Work | Spara och ladda. Order och lager sparas tillsammans eller inte alls. |
| Facade | `Fabriken.Skicka(order)` döljer resten för konsolen och Godot. |

### Behavioural

| Mönster | Kandidat i fabriken |
|---|---|
| Strategy | Val av transport: snabbast, billigast, lägst utsläpp. |
| Observer | Händelser som "transport framme" och "lager fullt". |
| Command | Spelarens kommandon, med kö och ångra. |
| State | Transportens livscykel: lastar, på väg, försenad, lossar, återvänder, trasig. |
| Template Method | `Terminal.Skicka()` med fasta steg där vissa steg skiljer sig per terminal. |
| Chain of Responsibility | Ordervalidering: vikt, farligt gods, tull, budget, kapacitet. |

### SOLID

| Princip | Var den prövas |
|---|---|
| S | Terminalen skriver aldrig till konsolen. Lager, produktion och transport är separata. |
| O | Ny transporttyp eller nytt tillval kräver en ny klass, inte ändrad kod. |
| L | Mars saknar båt. Vad händer om `SkapaBåt()` kastar ett undantag? |
| I | Små gränssnitt. En drönare tankas inte, ett tåg landar inte. |
| D | Core beror på `IKlocka`, `IRepository` och liknande, aldrig på filer, konsol eller Godot. |

## Code smells som signaler

Ett code smell är ofta signalen som pekar mot ett mönster. När jag ser ett smell i min kod noterar jag det i `BESLUT.md` innan jag refaktorerar.

| Code smell | Mönster att pröva |
|---|---|
| Samma switch på flera ställen | Factory Method, Strategy, State |
| Lång parameterlista i en konstruktor | Builder |
| Shotgun surgery vid ny transporttyp | Factory Method, Abstract Factory |
| God class, till exempel en `Fabrik` som gör allt | Facade utåt, uppdelning inåt (S) |
| Hårt beroende till databas eller fil | Repository, DI (D) |

Jag håller också koll på coupling (hur mycket en klass vet om en annan) och cohesion (hur väl delarna i en klass hör ihop).

## Faser

Varje fas skapar problemet som nästa mönster kan lösa. Avbockning sker på [framstegssidan](https://claude.ai/artifact/PiEqhJRqYTpA64h7NJ3BUY) och i issues i Transportfactory, inte här.

- Fas 1, grunden: fabriken producerar, en lastbil kör, konsolen visar varje tick. Inga mönster.
- Fas 2, fler transporter: if-kedja, sedan Simple Factory, sedan Factory Method.
- Fas 3, godset: Composite och Builder.
- Fas 4, transporterna lever: State och Observer.
- Fas 5, spelaren styr: Command, Chain of Responsibility och Strategy.
- Fas 6, tillval och prestanda: Decorator och Proxy.
- Fas 7, omvärlden: Adapter, Repository och Unit of Work.
- Fas 8, rymden: Abstract Factory och Liskov-problemet.
- Fas 9, inför Godot: Facade, Singleton-beslutet, SOLID-genomgång och färdig konsolmeny. Sedan Godot.

## Läs mer

- Lärarens wiki: [Problemlösning](https://mardby.se/w/index.php?title=Probleml%C3%B6sning)
- Refactoring.guru: [Design Patterns](https://refactoring.guru/design-patterns)
