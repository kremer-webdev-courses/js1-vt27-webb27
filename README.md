# JavaScript 1 VT27 – WEBB27

Kursrepo för JavaScript 1, klass WEBB27, våren 2027. Här ligger koden från lektionerna. Varje lektion har en egen branch med samma nummer som lektionen i kursplaneringen: `js1-01` är lektion 1.

Branchen för en lektion läggs upp efter lektionen.

## Hämta koden

Första gången:

```bash
git clone https://github.com/kremer-webdev-courses/js1-vt27-webb27.git
```

Byt till en lektion:

```bash
git fetch
git switch js1-01
```

Öppna sedan mappen i VS Code och starta `index.html` med Live Server.

Du kan också ladda ner koden utan Git: välj branch på GitHub, klicka på **Code** och sedan **Download ZIP**.

## Väderappen (`js1-13` och `js1-14`)

Kopiera `scripts/config.example.js` till `scripts/config.js` och klistra in din API-nyckel från OpenWeather. `config.js` står i `.gitignore` och hamnar inte på GitHub.

## TypeScript (`js1-15`)

Branchen startas med Vite i stället för Live Server:

```bash
npm install
npm run dev
```

## Lektioner

| Lektion | Innehåll |
| --- | --- |
| 1 | Kursintro, variabler & datatyper |
| 2 | Operatorer & villkor |
| 3 | Loopar & intro till funktioner |
| 4 | Funktioner, scope & closure |
| 5 | Arraymetoder: forEach, map, filter & find |
| 6 | Arraymetoder: reduce & sort, destructuring & spread |
| 7 | DOM-intro: querySelector & ändra element |
| 8 | DOM-grunder: skapa element, submit-event & todo-app |
| 9 | Rendering: data i array & renderfunktion |
| 10 | Detaljvy & localStorage: ändra poster och spara listan |
| 11 | Async: callbacks, promises & async/await |
| 12 | API & fetch |
| 13 | Väderappen: API-nyckel, query-parametrar & moduler |
| 14 | Väderappen klar, felsökning & projektstart |
| 15 | Klasser, TypeScript-grunder & handledning |
| 16 | Kodtestning, publicering & handledning |
| 17–18 | Redovisning och komplettering (ingen lektionskod) |
| 19 | Repetition: arraymetoder, DOM & rendering |
| 20 | Repetition: fetch, felhantering & TypeScript |
