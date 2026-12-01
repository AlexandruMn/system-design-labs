# FEATURE-DESIGN: Modificarea Watchlist-ului privat

| Câmp | Valoare |
|---|---|
| Tip document | Engineering design document, nivel mediu (o funcționalitate) |
| Status | Draft pentru review |
| Cititori | Ingineri care implementează Watchlist-ul |
| Document părinte | [SYSTEM-DESIGN.md](SYSTEM-DESIGN.md) |
| Contract | Laboratorul 5 (`POST /api/v1/watchlist/items`, `DELETE /api/v1/watchlist/items/{symbol}`, `GET /api/v1/watchlist`) |

---

## 1. Problemă și de ce are nevoie de design mediu

Utilizatorul adaugă și elimină Stock-uri din Watchlist-ul propriu. Rezultatul trebuie să fie corect chiar dacă cererea se repetă, răspunsul se pierde sau două cereri ajung în același timp.

**Ținta:** o modificare confirmată se vede 100% la următoarea citire a aceluiași utilizator, iar repetarea unei cereri nu produce duplicate și nu strică limita de 100 de elemente.

### De ce nu este o funcționalitate mică

- Implică mai multe containere: Dashboard Application, User Data Store, Market Data Store (verificarea Stock-ului) și Identity Provider.
- Are reguli de corectitudine și acces: proprietar din token, maximum 100 de elemente, doar Stock-uri active, fără duplicate.
- Are un eșec cu rezultat necunoscut: scrierea reușește, dar răspunsul se pierde.
- Are două soluții viabile pentru repetări sigure (secțiunea 6).

**Scop:** adăugare, eliminare și citire a Watchlist-ului propriu. **În afara scopului:** alerte, mai multe liste, partajare, ordonare personalizată.

---

## 2. Cerințe funcționale

### MUST

- **W-1** Identifică proprietarul numai din `sub` al tokenului validat. Niciun endpoint nu primește `userId` sau `owner_id`.
- **W-2** Adaugă un Stock în Watchlist-ul apelantului doar dacă Stock-ul există și este `active`.
- **W-3** Răspunde cu succes numai după ce scrierea este confirmată în User Data Store.
- **W-4** Tratează o adăugare repetată a aceluiași simbol ca succes, fără duplicat (`200` cu elementul existent).
- **W-5** Respectă limita de 100 de elemente chiar la cereri simultane.
- **W-6** Permite eliminarea unui Stock și atunci când acesta a fost delistat între timp.
- **W-7** Citește Watchlist-ul întotdeauna din User Data Store, nu din cache partajat.
- **W-8** Creează Watchlist-ul utilizatorului la prima adăugare (nu există pas separat de creare).

### SHOULD

- **W-9** Afișează în UI stare „necunoscut" dacă răspunsul nu a sosit, și reîncearcă sigur (clientul reîncearcă după timeout sau `429`, cu backoff și jitter).

### MUST NOT

- **W-10** Nu confirmă o modificare care nu a fost scrisă.
- **W-11** Nu dezvăluie dacă un simbol se află în Watchlist-ul altui utilizator (răspuns identic cu „nu există").
- **W-12** Nu modifică niciodată Market Data Store.

---

## 3. Calitate și volum de lucru

| ID | Măsură | Țintă | Condiție |
|---|---|---|---|
| WQ-1 | Citiri care văd o modificare confirmată | 100% | Același utilizator, orice citire după succes |
| WQ-2 | Latență `GET /watchlist` și `POST` / `DELETE`, p95 | ≤ 2 s | Regim normal și deschiderea pieței |
| WQ-3 | Duplicate sau elemente peste limită | 0 | Cereri repetate și simultane |
| WQ-4 | Disponibilitate | ≥ 99% | Ca la nivelul sistemului |
| WQ-5 | Acces la Watchlist-ul altui utilizator | 0 reușite | Orice cerere |

### Volum

| Operație | 3.000 utilizatori | Sursă |
|---|---:|---|
| `GET /watchlist`, stabil | 30 RPS | Laboratorul 2 |
| `GET /watchlist`, suplimentar la deschidere | 54 RPS | Laboratorul 2 |
| `POST` / `DELETE` | **≤ 5 RPS** | **Ipoteză** (Laboratorul 2 nu definește scrieri) |

**Ipoteze:** scrierile sunt mult mai rare decât citirile și nu determină dimensionarea. Se confirmă cu clientul. Dacă ipoteza e greșită cu un ordin de mărime, User Data Store tot are marjă, fiindcă cheile de acces sunt `owner_id` și (`watchlist_id`, `symbol`).

---

## 4. Arhitectură și contracte

### 4.1 Container View al funcționalității

```mermaid
flowchart LR
    User["Utilizator autentificat"]
    IdP["Identity Provider<br/>Extern"]

    subgraph Dashboard["Personal Investment Dashboard"]
        App["Dashboard Application<br/>Instanțe fără stare"]
        UserStore[("User Data Store<br/>watchlist, watchlist_item")]
        Replica[("Market Data Store<br/>Read Replica")]
    end

    User -->|"POST / DELETE / GET Watchlist, cu token"| App
    App -->|"Verifică token"| IdP
    App -->|"Verifică Stock existent și activ"| Replica
    App -->|"Tranzacție de scriere și citire Watchlist"| UserStore
```

Redis nu apare: Watchlist-ul nu intră în cache-ul partajat (W-7). Nicio instanță nu păstrează stare locală despre Watchlist, deci orice instanță poate servi orice cerere.

### 4.2 Componente în Dashboard Application

```mermaid
flowchart LR
    subgraph App["Dashboard Application"]
        Access["Access Control<br/>Validează token, produce owner_id"]
        WL["Watchlist<br/>Reguli de adăugare, eliminare, citire"]
        Catalog["Stock Lookup<br/>Verifică existența și starea active"]
    end
    UserStore[("User Data Store")]
    Replica[("Market Data Read Replica")]
    Access -->|"owner_id"| WL
    WL -->|"Verifică simbol"| Catalog
    Catalog --> Replica
    WL -->|"Tranzacție"| UserStore
```

| Componentă | Responsabilitate |
|---|---|
| Access Control | Validează tokenul și transmite doar `owner_id` |
| Watchlist | Aplică regulile din secțiunea 4.3 și execută tranzacția |
| Stock Lookup | Citește `stock.active` din read replica după `symbol` (cheia primară) |

### 4.3 Date și reguli (din Laboratorul 5)

| Entitate | Cheie | Reguli |
|---|---|---|
| `watchlist` | `watchlist_id`; `owner_id` **unic** | Un utilizator are cel mult un Watchlist |
| `watchlist_item` | (`watchlist_id`, `symbol`) | Cel mult un rând per Stock și Watchlist; `added_at` setat de server |

**Invarianți:**

1. Un `owner_id` are cel mult un `watchlist` (constrângere unică).
2. Un Stock apare cel mult o dată într-un Watchlist (cheie primară compusă).
3. Un Watchlist are cel mult 100 de elemente.
4. Un element nou se creează doar pentru un Stock `active`. Elementele existente rămân dacă Stock-ul este delistat.
5. `owner_id` vine exclusiv din token.

`watchlist_item.symbol` nu poate fi cheie externă către `stock`, deoarece `stock` este în Market Data Store, iar `watchlist_item` în User Data Store (stocări separate, Laboratorul 5). Existența Stock-ului se verifică în aplicație la adăugare (invariantul 4). Un Stock care dispare din Market Data Store nu apare în practică: Stock-urile delistate rămân marcate `active = false`.

**Tranziții legale pentru un simbol într-un Watchlist:**

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Prezent: POST (Stock activ, sub limită)
    Prezent --> Prezent: POST repetat (200, fără modificare)
    Prezent --> Absent: DELETE
    Absent --> Absent: DELETE repetat (404)
```

### 4.4 Contract (rezumat; schema completă în `openapi.yaml`)

| Cerere | Succes | Erori |
|---|---|---|
| `POST /api/v1/watchlist/items` `{symbol}` | `201` element nou; `200` element existent | `400 invalid_request`, `401`, `404 stock_not_found`, `409 stock_inactive`, `409 watchlist_full`, `429`, `503 unavailable` |
| `DELETE /api/v1/watchlist/items/{symbol}` | `204` | `400`, `401`, `404 watchlist_item_not_found`, `429`, `503` |
| `GET /api/v1/watchlist` | `200` cu `items`, `count`, `limit` | `401`, `429`, `503` |

---

## 5. Fluxuri și eșecuri

### 5.1 Flux normal: adăugare

```mermaid
sequenceDiagram
    actor U as Utilizator
    participant A as Dashboard Application
    participant M as Market Data Read Replica
    participant S as User Data Store

    U->>A: POST /watchlist/items {symbol}
    A->>A: Validează token și simbol (owner_id din token)
    A->>M: Citește stock după symbol
    M-->>A: exists, active = true
    A->>S: BEGIN
    A->>S: Creează watchlist pentru owner_id dacă lipsește (INSERT ... ON CONFLICT DO NOTHING)
    A->>S: Blochează rândul watchlist (SELECT ... FOR UPDATE)
    A->>S: Elementul există deja?
    alt Nu există
        A->>S: Număr elemente < 100?
        A->>S: INSERT watchlist_item
        A->>S: COMMIT
        S-->>A: Confirmat
        A-->>U: 201 + element
    else Există deja
        A->>S: COMMIT (fără modificare)
        A-->>U: 200 + element existent
    end
```

**Punct de succes:** `COMMIT` confirmat de User Data Store. Verificarea Stock-ului din replică nu face parte din tranzacție (alt store).

Blocarea rândului `watchlist` face ca două adăugări simultane pentru același utilizator să fie serializate. Astfel numărarea și inserarea nu pot depăși 100 de elemente. Utilizatori diferiți nu se blochează între ei.

### 5.2 Flux de eșec și recuperare: răspunsul se pierde

Scrierea reușește, dar răspunsul nu ajunge la client (timeout, conexiune întreruptă, instanță oprită după `COMMIT`).

```mermaid
sequenceDiagram
    actor U as Utilizator
    participant A as Dashboard Application
    participant S as User Data Store

    U->>A: POST /watchlist/items {AAPL}
    A->>S: Tranzacție + COMMIT
    S-->>A: Confirmat
    A--xU: Răspuns pierdut (timeout)
    Note over U: UI: "Nu am putut confirma"; starea este necunoscută
    U->>A: Repetă POST {AAPL}  (sau GET /watchlist)
    A->>S: Tranzacție: elementul există deja
    S-->>A: Confirmat, fără modificare
    A-->>U: 200 + element existent
    Note over U: UI: "În Watchlist"
```

Dacă `COMMIT` nu a avut loc, repetarea face adăugarea normală (`201`). În ambele cazuri starea finală este aceeași și nu există duplicat.

**Alte eșecuri:**

| Eșec | Rezultat | Recuperare |
|---|---|---|
| Replica Market Data Store indisponibilă la verificarea Stock-ului | `503 unavailable`, nimic nu se scrie | Clientul reîncearcă |
| Replica este în urmă și Stock-ul nou listat nu apare | `404 stock_not_found` | Clientul reîncearcă mai târziu; efect acceptat |
| Replica spune `active = true`, dar Stock-ul tocmai a fost delistat | Elementul se adaugă; are `active: false` și `unavailable` la citire | Se poate elimina oricând (W-6) |
| User Data Store indisponibil sau scriere eșuată | `503`, fără succes afirmat (W-10) | Clientul reîncearcă; operația este sigură la repetare |
| Instanța se oprește înainte de `COMMIT` | Tranzacția se anulează; nimic scris | Distribuitorul trimite repetarea la altă instanță |
| Două adăugări simultane, același utilizator, la 99 de elemente | Prima: `201`; a doua: `409 watchlist_full` | Blocarea rândului `watchlist` |
| Același utilizator, două dispozitive, aceeași adăugare | Una `201`, cealaltă `200` | Un singur rând |
| Token expirat sau invalid | `401` | Reautentificare |
| `429` | `Retry-After` | Backoff exponențial + jitter, maximum 3 încercări |

### 5.3 Eliminare cu răspuns pierdut

`DELETE` reușit, răspuns pierdut. Repetarea primește `404 watchlist_item_not_found`, pentru că elementul nu mai există. Un `404` la **repetarea propriei cereri** înseamnă „starea dorită există deja". UI-ul trebuie să trateze `404` după un retry ca succes și să reafișeze lista. Aceasta este consecința soluției alese (secțiunea 6).

### 5.4 Citire după scriere

`GET /watchlist` citește direct din User Data Store (leader), nu din cache sau replică. După un `COMMIT` confirmat, orice citire următoare vede modificarea (WQ-1).

---

## 6. Soluții și decizie

Ambele soluții răspund la aceleași cerințe: W-1…W-12, WQ-1…WQ-5.

### Soluția A: repetare sigură prin stare (fără cheie de idempotență)

Operația este definită prin starea dorită: „simbolul este în listă" / „simbolul nu este în listă". Cheia primară compusă și blocarea rândului `watchlist` garantează un singur rând și limita. O cerere repetată găsește starea deja atinsă și răspunde `200` (adăugare) sau `404` (eliminare).

- **Cerințe:** W-4 și WQ-3 prin cheia primară și blocare; W-3 prin `COMMIT` confirmat; WQ-1 prin citire din leader.
- **Beneficii:** nicio structură nouă; se potrivește exact contractului din Laboratorul 5; nu există expirare sau curățare; fiecare cerere se poate repeta oricând, indiferent de cât timp a trecut.
- **Costuri:** răspunsul la repetare nu este identic cu cel inițial (`200` în loc de `201`; `404` în loc de `204`), deci clientul trebuie să interpreteze rezultatul. Nu poate distinge „am șters eu" de „a șters alt dispozitiv".

### Soluția B: cheie de idempotență (`Idempotency-Key`)

Clientul trimite un identificator unic pe cerere. Serverul salvează în aceeași tranzacție (`owner_id`, cheie, hash al cererii, răspunsul) și, la repetare, returnează răspunsul salvat.

- **Cerințe:** W-4 și WQ-3 la fel ca A (cheia primară rămâne necesară pentru limită); răspunsul la repetare este identic (`201` / `204`). WQ-1 neschimbat.
- **Beneficii:** repetarea primește exact același răspuns; clientul nu interpretează coduri diferite.
- **Costuri:** tabel nou, expirare și curățare a cheilor, validarea reutilizării aceleiași chei cu alt corp; contract de modificat față de Laboratorul 5; o repetare după expirarea cheii se comportă ca în A oricum.

### Comparație

| Criteriu | A: repetare prin stare | B: Idempotency-Key |
|---|---|---|
| Duplicate / limită (WQ-3) | Garantat de cheie primară și blocare | La fel; cheia primară tot necesară |
| Răspuns la repetare | `200` / `404` (diferit de primul) | Identic cu primul |
| Structuri noi | Niciuna | Tabel de chei, expirare, curățare |
| Schimbare de contract (Lab 5) | Niciuna | Antet nou, comportament nou |
| Repetare după mult timp | La fel de sigură | Depinde de expirarea cheii |
| Efort de implementare și test | Mic | Mediu |

### Decizie (ADR)

| Câmp | Înregistrare |
|---|---|
| Status | Propusă |
| Context | Operațiile sunt adăugare/eliminare dintr-o mulțime cu cheie naturală (`watchlist_id`, `symbol`). Scrierile sunt rare (≤ 5 RPS, ipoteză). Contractul din Laboratorul 5 este deja definit pe starea dorită. |
| Decizie | **Soluția A.** |
| Alternativă | B: `Idempotency-Key` cu răspuns salvat. |
| Motiv decisiv | Cheia primară și blocarea rândului sunt oricum necesare pentru limită și duplicate. Cheia de idempotență ar adăuga un tabel, expirare și curățare pentru un câștig doar de formă a răspunsului. |
| Consecință negativă | La repetarea unui `DELETE` clientul primește `404`, nu `204`, și trebuie să trateze `404` după retry ca succes. Serverul nu poate spune dacă ștergerea a fost a aceluiași client sau a altui dispozitiv. |
| Când se reia | Dacă apar clienți care nu pot interpreta `404` / `200`, sau dacă produsul adaugă operații non-idempotente pe Watchlist (de exemplu note sau ordonare). |

---

## 7. Plan de implementare

1. Constrângeri în User Data Store: unic pe `watchlist.owner_id`, cheie primară (`watchlist_id`, `symbol`).
2. Funcție de adăugare în tranzacție: creare Watchlist dacă lipsește → blocare → verificare existență → verificare limită → inserare → `COMMIT`.
3. Funcție de eliminare: ștergere după (`watchlist_id`, `symbol`); `404` dacă nu a șters nimic.
4. Stock Lookup: citire `active` din replică, cu răspuns `404` / `409` / `503` conform contractului.
5. Maparea erorilor la formatul unic de eroare și la `requestId`.
6. Ajustare UI: stare „necunoscut" la timeout; `404` după retry de `DELETE` tratat ca succes.
7. Metrici: rata de `409 watchlist_full`, `503`, latență p95 pe operație, durata blocărilor.

### Plan de verificare

| Test | Verifică |
|---|---|
| Adăugare repetată de 2 ori | Un singur rând; `201` apoi `200` |
| Adăugare simultană la 99 de elemente (2 cereri, aceeași listă) | Un singur rând nou; a doua cerere primește `409 watchlist_full` |
| Două cereri simultane pentru primul element al unui utilizator nou | Un singur `watchlist`; fără eroare de cheie duplicată vizibilă |
| Oprirea instanței între `COMMIT` și răspuns, apoi repetarea | Stare corectă; fără duplicat |
| Citire imediat după succes, pe 100 de repetări | 100% văd modificarea (WQ-1) |
| Token al utilizatorului B pe simbolul utilizatorului A | `404`, nu dezvăluie existența (W-11) |
| Stock delistat: adăugare / eliminare / citire | `409` / `204` / afișat cu `active: false` |
| User Data Store oprit în timpul scrierii | `503`; nimic nu e afișat ca succes |
| Replica Market Data Store oprită | `503` la adăugare; citirea și eliminarea funcționează |

---

## 8. Riscuri și întrebări deschise

### Riscuri

| ID | Risc | Efect | Răspuns | Owner |
|---|---|---|---|---|
| WR-1 | Verificarea Stock-ului în replică și scrierea în User Data Store sunt în stocări diferite | Se poate adăuga un Stock tocmai delistat | Acceptat; elementul se poate elimina; se afișează `active: false` | Inginer backend |
| WR-2 | Blocarea rândului `watchlist` crește latența la cereri simultane ale aceluiași utilizator | Latență la scrieri | Scriere scurtă în tranzacție; măsoară durata blocării | Inginer backend |
| WR-3 | Clientul tratează greșit `404` la retry de `DELETE` | Utilizatorul vede o eroare deși ștergerea a reușit | Regulă documentată și test de client | Inginer frontend |
| WR-4 | Replica rămâne în urmă pentru Stock-uri nou listate | `404` fals la adăugare | Acceptat pentru V1; monitorizează lag | Inginer de platformă |

### Întrebări deschise

| Întrebare | Next action | Owner | Răspuns necesar |
|---|---|---|---|
| Care este rata reală de scrieri `POST` / `DELETE`? | Confirmă cu clientul; măsoară după lansare | Product owner | Înainte de acceptarea designului (nu blochează, dar confirmă ipoteza) |
| Se șterge Watchlist-ul când utilizatorul își închide contul la IdP? | Decide politica de păstrare a datelor | Product owner + securitate | Înainte de lansare |
| Este acceptabil `404` la repetarea `DELETE` pentru clienții mobili? | Verifică cu echipa de frontend | Inginer frontend | În implementare |
| Limita de 100 se schimbă? | Confirmă cu clientul | Product owner | În implementare |
