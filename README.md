# Stapsgewijze inleiding tot het React-framework

📖 **Lees de tutorial: [https://stahe.github.io/nl-react-etape-par-etape-sept-2026/](https://stahe.github.io/nl-react-etape-par-etape-sept-2026/)**

Deze cursus leert u hoe u met de bibliotheek [React](https://react.dev) 19.3 een webapplicatie bouwt: een **single-page-applicatie** (SPA), waarvan de pagina's **in de browser** worden gerenderd op basis van JSON-gegevens van een server.

Hij sluit aan op de cursus [Stapsgewijze inleiding tot het webframework NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/), biedt een ander perspectief en volgt de opzet van de cursussen [Stapsgewijze inleiding tot het framework Vue.js](https://stahe.github.io/nl-vuejs-step-by-step-sept-2026/) en [Stapsgewijze inleiding tot het framework Angular](https://stahe.github.io/nl-angular-etape-par-etape-sept-2026/): dezelfde server, dezelfde pagina's, geschreven in de React-stijl.

| NestJS-cursus | React-cursus |
|---|---|
| de server genereert de HTML-pagina's (Handlebars) | de browser genereert de pagina's (React) |
| de browser toont wat hij ontvangt | de server levert alleen JSON |
| controllers, views, `res.render` | componenten, router, hooks |
| guards `JwtAuthGuard`, `RolesGuard` | router-guards (React Router-middleware); de server houdt zijn eigen bij |
| woordenboeken gelezen door de server | woordenboeken aan de clientzijde (i18next); de server levert alleen sleutels |
| flashbericht in een cookie | flashbericht in een toestandsopslag (state store) |

De pagina's zelf blijven echter ongewijzigd: het zijn dezelfde als die van de applicatie **RdvMedecins**, die al met de andere frameworks is gepresenteerd.

## De aanpak: veel korte voorbeelden, daarna een casus

De cursus is opgebouwd rond **25 korte voorbeelden**, elk gericht op één enkel concept. Ze vormen samen één Vite-project: één enkele opdracht `npm install`, gevolgd door `npm start <voorbeeld>` om er een uit te voeren.

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Aan de slag | een Vite-project, functiecomponenten, JSX, toestand (`useState`, `useReducer`), gebeurtenissen, gecontroleerde velden, validatie, React Hook Form, opmaak (`Intl`) | 01–09 |
| Componenten | props, functie-props, `children`, levenscyclus (`useEffect`, `useEffectEvent`), contexten, eigen hooks, bevestigingsvenster (`createPortal`) | 10–16 |
| Routing | React Router 8: routes, parameters, query, lazy loading, `<title>`, middleware | 17–18 |
| Asynchrone bewerkingen en gedeelde toestand | timers, debounce, verlopen antwoorden, `use()` + `<Suspense>`, Zustand, `localStorage`, `<Activity>` | 19–20 |
| Internationalisering | i18next / react-i18next: parameters, meervouden, datums, bedragen | 21 |
| De server: een blackbox | installatie van de JSON-server, zijn API, 48 voorbeelden met `curl` | – |
| Communiceren met de server | `fetch`, Vite-proxy, `httpOnly`-cookies, `useActionState`, API-toegangslaag, TanStack Query, servergegenereerde fouten gekoppeld aan velden | 22–25 |

Elk voorbeeld wordt gepresenteerd met zijn volledige code, regel voor regel toegelicht, en een schermafbeelding van de uitvoering.

## De server: een blackbox

De server is de NestJS-server uit de vorige les, waarvan de controllers **JSON** teruggeven – dezelfde als voor de Vue.js- en Angular-clients. Deze les behandelt hem als een **blackbox**: we installeren hem, bestuderen zijn API en bevragen hem met `curl` – maar we hoeven zijn code niet te lezen (die is meegeleverd en toegelicht voor wie nieuwsgierig is).

- Alle fouten hebben hetzelfde formaat: `{ "statusCode": 409, "cle": "ERRORS.LOGIN_TAKEN", "params": {...}, "champs": {...} }` — **sleutels** voor de vertaling, nooit echte tekst;
- authenticatie via een JWT-token in een `httpOnly` / `sameSite=strict`-cookie: de JavaScript-code aan de clientzijde ziet het token nooit;
- CSRF-bescherming: `sameSite`-cookie, en alle POST-verzoeken moeten in JSON zijn;
- een „testmodus" voor de CAPTCHA, zodat de API met `curl` kan worden bevraagd.

## De casus: de React-client van RdvMedecins

Een complete applicatie voor het **maken van afspraken bij een medische praktijk**, met **alle** bestanden (ongeveer veertig) opgesomd en toegelicht.

- **Modern React**: functiecomponenten en hooks, formulieracties, `<title>` in componenten, React Router 8 in de „data"-modus (middleware, op aanvraag geladen pagina's), TanStack Query voor servergegevens, Zustand voor gedeelde toestand.
- **Drie rollen**: `ADMIN` (beheert artsen en cliënten), `DOCTOR` (plant afspraken in en annuleert ze), `USER` (de patiënt: maakt afspraken voor zichzelf, beheert zijn account).
- **Privacy**: een patiënt ontvangt nooit de namen van andere patiënten – de server stuurt ze niet mee.
- **Volledige paginatoestand in de URL**: `/agenda?idMedecin=1&jour=2026-10-05&reserver=7` opent het boekingsvenster opnieuw na F5; de knoppen Vorige/Volgende werken.
- **Validatie aan de serverzijde**: formulieren tonen de door de API teruggegeven fouten onder elk veld; optimistische vergrendeling, dubbele namen, reeds gebruikte login, enz.
- **Sessie**: hersteld na F5 (`GET /api/auth/moi`), verlopen wordt op één plaats afgehandeld (de functie die alle verzoeken gemeen hebben, antwoord 401).
- **Frans / Engels**, vertaalde tabbladtitels, met het toetsenbord bedienbaar bevestigingsvenster, Bootstrap 5.
- **Uitrol**: de gecompileerde client wordt door de JSON-server zelf geserveerd (dezelfde origin, geen CORS).

## Inhoud van de repository

```
exemples-react/            de 25 korte voorbeelden (een enkel Vite-project)
rdvmedecins-nestjs-json/   de JSON-server van RdvMedecins (de „blackbox")
rdvmedecins-react/         de React-client van de casus
```

## Technologieën

React 19.3 · TypeScript 6.0 · Vite 8 · React Router 8.4 · TanStack Query 5 · Zustand 5 · i18next 26 / react-i18next 17 · React Hook Form 7 (voorbeeld 08) · Bootstrap 5.3 · aan de serverzijde: NestJS 10 · TypeORM · MySQL 8 / MariaDB · Passport JWT · svg-captcha

## Vereisten

- Basiskennis van JavaScript (of TypeScript), HTML en het HTTP-protocol.
- Node.js 24 (of minstens 22.22), Visual Studio Code, de browserextensie React Developer Tools en een MySQL-server (bijv. Laragon onder Windows) voor de JSON-server. Installatie-instructies staan in de bijlagen van de cursus.

## Auteur

Deze cursus, de voorbeelden, de JSON-server en de casus zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (september 2026), in opdracht van **Serge Tahé**.
