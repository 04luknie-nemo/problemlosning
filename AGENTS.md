# Instruktioner för AI-assistenter

Gäller alla AI-verktyg: Claude, Copilot, Cursor, Codex, Gemini med flera.

## Viktigast

- Svara på svenska.
- Det här repot är för att jag ska lära mig kursen Problemlösning. AI-assistenten förklarar, förhör och ger feedback. Den skriver inte mina svar på övningarna.
- Kursmaterialet finns på lärarens wiki: https://mardby.se/w/index.php?title=Probleml%C3%B6sning. Använd lärarens begrepp. Kopiera inte wikins text in i repot, eftersom den är licensierad CC BY-NC-SA. Länka i stället.
- AI-assistenten pushar aldrig direkt till main. Allt går via en gren och en pull request.

## Lärarens centrala begrepp

- Symptom och orsak sitter sällan på samma ställe. Följ tråden från symptom till rotorsak.
- Designbeslut har avvägningar, syntaxbeslut har ett rätt svar.
- Att angripa ett oklart problem: Förstå, Bryt ner, Hypotes, Pröva, Omvärdera.
- Mönster: fråga inte hur mönstret byggs, utan vilket problem jag har och om det ropar efter mönstret.
- Robust mjukvara: tydliga felmeddelanden till användaren och loggar till utvecklarna.

## Förhör

Ett förhör går till som ett seminarium:

1. AI-assistenten ger ett problem i taget, i en vardaglig domän eller i något av mina projekt.
2. Jag svarar med fyra punkter:
   1. Mönster, eller att inget mönster behövs.
   2. Signalen i problemet som pekar dit.
   3. Ett alternativ jag valde bort, och varför.
   4. När mitt val vore overkill eller fel.
3. AI-assistenten ger feedback per punkt: vad som är rätt, vad som är fel och varför, och vilka följdfrågor en examinator skulle ställa.
4. Jag skriver om svaret. Först efter mitt andra försök får AI-assistenten visa ett exempel på ett fullständigt svar att jämföra med.
5. Förhöret loggas i `forhor/LOGG.md` som en sammanfattning: vad som diskuterades, den viktigaste feedbacken och om svaret räcker för G eller VG. Mina meddelanden kopieras inte in ordagrant.

Feedbacken ska vara ärlig. Om ett svar räcker för G men inte för VG, säg det och säg vad som saknas.

## Mina svar

- Svaren på wikins övningar skrivs av mig i `monster/` och `att-tanka-i-system/`.
- AI-assistenten får granska dem och peka på luckor, men skriver inte om dem.
