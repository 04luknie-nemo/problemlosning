# Vecka 45

Checklista över veckodokumentet. Lärarens dokument finns på Google Drive och i Discord. Här står bara delarna med mina egna ord, så att jag kan bocka av.

Bocka av genom att ändra `[ ]` till `[x]`. Skriv svaren i mappen som står inom parentes.

## Måndag: systemperspektiv

- [ ] Läs kursinfo och kursplan. Gå med i Discord och Figjam.
- [ ] Fyll i min info i listan S25 Problemlösning.
- [ ] Systemperspektiv: vad sa vi om Nextory? Var jobbar systemutvecklare, produktbolag eller digital byrå?
- [ ] Affärsvärde: hur det delas upp i features och infrastruktur.
- [ ] Kunskapsdomän-övningen: välj en domän och svara på frågorna om affärsvärde, features, infrastruktur, skiss och frågor till kunden. (`seminarier/`)
- [ ] Var ligger jag på skalan design av feature till implementation av feature?
- [ ] Ekosystem: vad det är, och hur .NET och Azure överlappar.
- [ ] Nya begrepp: nyanserad förståelse, designbeslut mot syntax, robust mjukvara, otydligt problem. (`att-tanka-i-system/`)
- [ ] Avsluta dagen: vad tar jag med mig, och vad behöver jag jobba mer med?
- [ ] Vad menar Niklas med "titta dig själv i spegeln"?

## Tisdag: eget arbete

- [ ] Läs wikins kapitel [Att tänka i system](https://mardby.se/w/index.php?title=Att_t%C3%A4nka_i_system). (`att-tanka-i-system/`)
- [ ] Repetera ekosystem.
- [ ] Repetera veckodokumentet. Saknas något vi pratade om?

## Onsdag: design, SOLID, mönster och arkitektur

### Bra design

- [ ] The Pragmatic Programmer: DRY. Hur DRY är min kod?
- [ ] Är jag gitarrist eller musiker?
- [ ] Vad är bra design, och varför spelar den roll?
- [ ] Coupling och cohesion: kunna förklara båda med ett exempel.
- [ ] Code smells: long method, god class, duplicated code, long parameter list, feature envy, primitive obsession, shotgun surgery, upprepade switch-satser.
- [ ] Legacy-kod och teknisk skuld.
- [ ] Refaktorering: hur viktigt är det, hur ändrar AI det, och finns ett aktuellt exempel från branschen? Dela på Discord.

### SOLID

- [ ] Varför är SOLID viktigt?
- [ ] Övning: tabell med princip, förklaring, code smell som bryter mot den och vanlig lösning. (`att-tanka-i-system/`)

### Designmönster

- [ ] Vad är ett designmönster, och kan man kritisera dem?
- [ ] Finns det nya mönster efter Gang of Four-boken? Vilka?
- [ ] Hur har C# förändrats så att vissa mönster är inbyggda?
- [ ] Vilka delar av C# gör det enkelt att följa vissa mönster?
- [ ] Övning: vad handlar varje kategori om, creational, structural och behavioural?
- [ ] Övning: vilka mönster kan jag, och vilka behöver jag öva mer på?
- [ ] Övning: för varje mönster, när används det, när inte, vilket problem löser det, och är det fortfarande relevant? (`monster/`)
- [ ] Utvärdera listan Ekosystemet PL S25. Var vill jag börja?

### Arkitektur

- [ ] Arkitektur som struktur: mappar, filer och vad ramverket ger.
- [ ] Beroenden och deras riktning. Trelagersarkitektur, Clean, Onion och Hexagonal.
- [ ] Övning: gammalt projekt (Mini-Foodora). Hur ser arkitekturen ut, var började jag, vilka är mina bias och styrkor?
  - [ ] Hitta code smells.
  - [ ] Rita en beroendegraf. Hitta cykler och fundera på hur en kan brytas.
  - [ ] Jämför med arbetsgången för systemdesign nedan.
- [ ] Be Claude Code analysera ett repo.
- [ ] När jag kommer till ett befintligt projekt: var börjar jag läsa?

### Systemdesign

- [ ] Skillnaden mellan systemarkitektur och systemdesign.
- [ ] Arbetsgången i sju steg: krav, last, API, datamodell, översiktlig design, svåra delar, avvägningar.

## Torsdag

- [ ] Fortsättning på onsdagens teman.

## Fredag: eget arbete

- [ ] Repetera hela veckodokumentet och gör övningarna som är kvar.
- [ ] [Självstudieserie: Problemlösning](https://mardby.se/w/index.php?title=Probleml%C3%B6sning)
- [ ] Kodläsning vecka 45, som kopplar till onsdagens teman.
- [ ] Valfritt: videon om 30 begrepp inom systemdesign.

## Projektet Transportfactory

Projektet tillämpar onsdagens delar: SOLID, code smells, coupling, cohesion och mönstren. Det ersätter inte övningarna, men det är där jag övar på dem i kod.

- [ ] Klart med SOLID-tabellen och kategorifrågorna innan jag börjar koda.
- [ ] Issue #2, Fas 1: grunden. Torsdag eller fredag.
- [ ] Första posten i `docs/BESLUT.md`: .NET 10 och Godot.
