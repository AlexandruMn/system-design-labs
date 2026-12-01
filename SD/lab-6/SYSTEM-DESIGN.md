# SYSTEM-DESIGN: Personal Investment Dashboard

| Câmp | Valoare |
|---|---|
| Tip document | Engineering design document, nivel înalt (tot sistemul) |
| Status | Draft pentru review |
| Cititori | Product owner, ingineri backend, ingineri de platformă |
| Bazat pe | Laboratoarele 1–5 |
| Document legat | [FEATURE-DESIGN.md](FEATURE-DESIGN.md): modificarea Watchlist-ului privat |

---

## 1. Problemă și scop

### Problema

Un investitor individual vrea să urmărească acțiuni americane fără să deschidă mai multe produse. Are nevoie de o imagine rapidă a pieței, de prețul și istoricul unui Stock și de o listă privată de Stock-uri urmărite.

**Promisiunea produsului:** Dashboard-ul arată date de piață cu întârziere cunoscută (aproximativ 15 minute), spune explicit când un preț este vechi sau lipsește (`Stale` / `Unavailable`) și nu afișează niciodată un preț inventat. Watchlist-ul este privat, iar o modificare confirmată se vede imediat la următoarea citire.

### Actori

| Actor | Rol |
|---|---|
| Utilizator autentificat | Răsfoiește piața, citește prețuri și istoric, administrează propriul Watchlist |
| Identity Provider (extern) | Autentifică utilizatorul și emite tokenul; Dashboard-ul nu stochează conturi |
| Market Data Provider (extern) | Furnizează date de piață întârziate; poate fi lent, poate limita cererile sau poate trimite date invalide |

### Obiective

- Overview, Trending, filtrare și căutare de Stock-uri.
- Detaliu Stock cu ultimul preț acceptat și istoric zilnic.
- Watchlist privat: citire, adăugare, eliminare.
- Sincronizare periodică a datelor de piață, independentă de traficul utilizatorilor.

### Non-goals

- Tranzacționare, Orders, Holdings, profit/pierdere.
- Prețuri în timp real (doar date întârziate).
- Alerte, notificări, SSE, partajare publică a Watchlist-ului.
- ETF, fonduri, preferred stocks, crypto; alte piețe în afară de Nasdaq și NYSE.
- Gestionarea conturilor (login, parole): rămâne la Identity Provider.

### Constrângeri principale

- Piața SUA, Nasdaq + NYSE, common stock + ADR (≈ 5.384 Stock-uri).
- Citirile utilizatorului **nu** apelează Market Data Provider; datele vin doar din ce a acceptat Collector-ul.
- Prospețimea se măsoară după `provider_timestamp`, nu după ora la care a fost pus un obiect în cache.
- Istoric la 1 minut, retenție 1 an.
- Produs informativ, nu critic: disponibilitate țintă 99%.

---

## 2. Cerințe funcționale

### MUST

- **FR-1** Afișează Overview cu paginare și sortare după simbol sau `trending` (ordonare după `abs(changePercent)`, apoi simbol).
- **FR-2** Permite filtrare (`exchange`, `type`, `active`) și căutare (`q`, 2–50 caractere, după simbol sau nume).
- **FR-3** Afișează detaliul Stock și ultimul preț acceptat cu `providerTimestamp` și starea `current` / `stale` / `unavailable`.
- **FR-4** Afișează istoricul zilnic al unui Stock pentru cel mult 366 de zile, inclusiv pentru Stock-uri delistate.
- **FR-5** Permite utilizatorului să citească, să adauge și să elimine Stock-uri din propriul Watchlist (maximum 100).
- **FR-6** Colectează date de la furnizor la fiecare minut, le validează și le salvează doar dacă sunt acceptate.
- **FR-7** Autentifică fiecare cerere prin tokenul emis de Identity Provider; proprietarul Watchlist-ului vine doar din token.
- **FR-8** Păstrează ultima valoare validă când o sincronizare eșuează.

### SHOULD

- **FR-9** Reîncearcă automat după `429` conform `Retry-After`, cu backoff exponențial și jitter (comportament de client).
- **FR-10** Preîncarcă înainte de deschiderea pieței cache-ul pentru top 150 de Stock-uri, Overview implicit și cel mult 20 de căutări frecvente. Excepție permisă: dacă preîncărcarea nu se termină, cererile merg prin fallback la read replicas, în limita capacității.

### MUST NOT

- **FR-11** Nu afișează `0` în locul unui preț lipsă.
- **FR-12** Nu apelează Market Data Provider dintr-o cerere a utilizatorului.
- **FR-13** Nu pune date private (Watchlist) în cache-ul partajat.
- **FR-14** Nu returnează Watchlist-ul altui utilizator și nu primește `userId` de la client.
- **FR-15** Nu raportează succes pentru o modificare de Watchlist înainte ca scrierea să fie confirmată.

---

## 3. Calitate și volum de lucru

Țintele sunt cele din Laboratoarele 2 și 4. Fiecare are măsură, valoare și condiție.

| ID | Măsură | Țintă | Condiție |
|---|---|---|---|
| QR-1 | Latență Stock price, p95 | ≤ 1 s | Ore de tranzacționare, inclusiv deschiderea pieței; 720 RPS (3.000 utilizatori + marjă 20%) |
| QR-2 | Latență pentru toate citirile corecte, p95 | ≤ 2 s | Regim normal și deschiderea pieței |
| QR-3 | Disponibilitate | ≥ 99% | Măsurată separat: ore de tranzacționare (buget 81,9 min / 30 zile) și restul zilei (buget 350,1 min / 30 zile) |
| QR-4 | Prețuri clasificate corect după `provider_timestamp` | 100% | ≤ 15 min `current`; 15–30 min `stale`; > 30 min sau lipsă `unavailable` |
| QR-5 | Citiri Watchlist care văd o modificare deja confirmată (același utilizator) | 100% | Orice citire după răspunsul de succes |
| QR-6 | Capacitate Stock price | ≥ 720 RPS | După pierderea unei instanțe Dashboard (4 × 250 − 250 = 750 RPS) |
| QR-7 | Frecvență sincronizare | la fiecare 1 minut | Furnizor sănătos |

### Volum de lucru (din Laboratorul 2)

| Nivel | Trafic stabil | La deschiderea pieței (cu marjă 10%) |
|---|---:|---:|
| 300 utilizatori | 79,2 RPS | 103 RPS |
| 3.000 utilizatori | 792 RPS | 1.030 RPS |
| 30.000 utilizatori | 7.920 RPS | 10.296 RPS |

Stock price este citirea dominantă: 6.000 din 7.920 RPS la 30.000 de utilizatori.

### Ipoteze

| ID | Ipoteză | Cum se verifică |
|---|---|---|
| A-1 | Comportamentul utilizatorilor (ponderi și frecvențe din Laboratorul 2) este cel primit de la client. | Confirmare cu clientul și măsurare după lansare |
| A-2 | O instanță Dashboard procesează în siguranță 250 RPS pentru Stock price; o read replica 400 RPS. | Load test |
| A-3 | Dimensionarea din Laboratorul 4 nu se bazează pe rata de cache hit; funcționează și cu cache gol. | Load test cu cache gol |
| A-4 | Furnizorul oferă date întârziate cu cel mult 15 minute în condiții normale. | Contract cu furnizorul, monitorizare `provider_timestamp` |
| A-5 | Un token valid rămâne acceptat până la `exp`, chiar dacă Identity Provider-ul este indisponibil pentru autentificări noi. | Confirmare cu echipa de securitate |

**Notă importantă:** Laboratorul 4 dimensionează infrastructura pentru **3.000 de utilizatori** (4 instanțe, 2 read replicas). Nivelul de 30.000 de utilizatori și 10.296 RPS este țintă de capacitate, dar nu este încă dimensionat (vezi R-1).

---

## 4. Arhitectură

### 4.1 System View

```mermaid
flowchart LR
    User["Utilizator autentificat<br/>Urmărește Stocks și administrează Watchlist"]
    Dashboard["Personal Investment Dashboard<br/>Sistemul analizat"]
    IdP["Identity Provider<br/>Sistem extern"]
    Provider["Market Data Provider<br/>Sistem extern"]

    User -->|"Citește piața, prețuri, istoric; modifică Watchlist"| Dashboard
    User -->|"Se autentifică"| IdP
    Dashboard -->|"Verifică tokenul / obține cheile de verificare"| IdP
    Dashboard -->|"Solicită periodic date de piață"| Provider
    Provider -->|"Date întârziate, rate limit sau eroare"| Dashboard
```

Limita sistemului: tot ce este în interiorul `Dashboard` este operat de echipă. Identity Provider și Market Data Provider sunt dependențe externe.

### 4.2 Container View (overview)

```mermaid
flowchart LR
    User["Utilizator autentificat"]
    IdP["Identity Provider<br/>Sistem extern"]
    Provider["Market Data Provider<br/>Sistem extern"]

    subgraph Dashboard["Personal Investment Dashboard"]
        LB["Traffic Distributor<br/>L7, round robin"]
        App["Dashboard Application<br/>4 instanțe fără stare, cu cache local L1"]
        Redis[("Redis<br/>Cache partajat L2, fără persistență")]
        Collector["Market Data Collector<br/>Sincronizare la 1 minut"]
        Leader[("Market Data Store<br/>Write Leader")]
        Replicas[("Market Data Store<br/>2 Read Replicas")]
        UserStore[("User Data Store<br/>Watchlist-uri private")]
    end

    User -->|"Cereri HTTP"| LB
    LB --> App
    App -->|"Verifică token"| IdP
    App -->|"Cache public"| Redis
    App -->|"Citiri publice la cache miss"| Replicas
    App -->|"Citește și modifică Watchlist"| UserStore
    Collector -->|"Cere date"| Provider
    Collector -->|"Scrie date acceptate"| Leader
    Leader -->|"Replicare"| Replicas
```

### Responsabilități

| Container | Responsabilitate |
|---|---|
| Traffic Distributor | Distribuie cererile între instanțele pregătite; scoate instanțele care nu mai sunt `ready` |
| Dashboard Application | Verifică identitatea, validează input, servește citirile, aplică regulile `current` / `stale` / `unavailable`, administrează Watchlist-ul. Instanțele sunt înlocuibile |
| Redis | Cache partajat pentru Stock price, Overview public și Search public. Nu este sursă de adevăr |
| Market Data Collector | Singurul client al furnizorului. Validează și acceptă datele, salvează progresul sincronizării |
| Market Data Store | Stocks, ultimul preț, istoric. Doar Collector-ul scrie; Dashboard citește din replici |
| User Data Store | Watchlist-uri private; scris doar de Dashboard în numele proprietarului din token |

### Înregistrări care stabilesc starea importantă

| Stare | Înregistrare care o stabilește | Păstrată în |
|---|---|---|
| Prețul acceptat al unui Stock | `latest_price` (cu `provider_timestamp`) | Market Data Store (leader) |
| Istoric de preț | `price_point` | Market Data Store |
| Progresul sincronizării | `sync_run` (rezultat și cel mai nou `provider_timestamp`) | Market Data Store |
| Ce urmărește un utilizator | `watchlist`, `watchlist_item` | User Data Store |
| Starea prețului (`current` / `stale` / `unavailable`) | **Nu se stochează**; se derivă la citire din `now − provider_timestamp` | |

Cache-ul (L1, Redis) nu stabilește nicio stare: poate fi pierdut oricând și se reconstruiește din stocările durabile.

---

## 5. Flux principal și eșecuri

### Parcursul utilizatorului: de la piață la Watchlist

```mermaid
sequenceDiagram
    actor User as Utilizator
    participant IdP as Identity Provider
    participant D as Dashboard

    User->>IdP: Se autentifică
    IdP-->>User: Token
    User->>D: Deschide Stock-urile trending (cu token)
    D-->>User: Listă cu prețuri și stări
    User->>D: Deschide detaliul unui Stock
    D-->>User: Detaliu, preț, ora furnizorului, istoric
    User->>D: Adaugă Stock-ul în Watchlist
    D->>D: Salvează și confirmă scrierea
    D-->>User: Succes
    User->>D: Citește Watchlist-ul
    D-->>User: Lista include Stock-ul adăugat
```

**Punct de succes:** modificarea Watchlist-ului este confirmată în User Data Store. Abia după aceea Dashboard-ul răspunde cu succes (FR-15). Următoarea citire a aceluiași utilizator trebuie să includă Stock-ul (QR-5).

Colectarea datelor de la furnizor nu face parte din acest parcurs. Rulează separat, la 1 minut, și produce datele pe care parcursul le citește.

### Rezultatul vizibil pentru utilizator la eșecul unei dependențe

| Dependență care eșuează | Ce vede utilizatorul |
|---|---|
| Market Data Provider (timeout, rate limit, date invalide) | Datele rămân cele acceptate anterior. Prețul devine `Stale` între 15 și 30 de minute și `Unavailable` după 30. Niciodată `0` |
| Market Data Store (citire) | Prețul / Overview public: `Unavailable`. Watchlist-ul rămâne funcțional (alt store) |
| Redis | Utilizatorul nu observă eșecul; cererile merg la read replicas, în limita capacității |
| Capacitatea replicilor epuizată | `Unavailable` pentru cererile peste limită, nu trafic nelimitat spre store |
| User Data Store (scriere) | „Modificarea nu a fost confirmată"; nu se afișează succes (vezi FEATURE-DESIGN) |
| Identity Provider | Autentificările noi nu merg. Tokenurile deja emise rămân valide până la `exp` (ipoteza A-5) |
| O instanță Dashboard | Distribuitorul o scoate; cererile merg la celelalte 3 (750 RPS ≥ 720 RPS) |

---

## 6. Soluții și decizie

Ambele soluții răspund la aceleași cerințe (FR-1…FR-15, QR-1…QR-7) și la aceeași problemă: servirea citirilor de piață la 720 RPS pentru Stock price cu prospețime corectă.

### Soluția A: citire din stocare durabilă, cu replici și două niveluri de cache (Laboratorul 4)

Collector-ul scrie în Market Data Store (leader). Instanțele Dashboard fără stare citesc din L1 (5 s pentru preț), apoi Redis (30 s), apoi din read replicas, și verifică mereu `provider_timestamp`.

- **Cerințe:** QR-1 prin cache + 2 replici (2 × 400 = 800 RPS ≥ 720 RPS chiar cu cache gol); QR-6 prin 4 instanțe; QR-4 pentru că starea se derivă la fiecare citire; QR-3 pentru că pierderea Redis sau a unei instanțe nu oprește citirile.
- **Beneficii:** instanțe înlocuibile, recuperare simplă (cache gol se reconstruiește), sursă de adevăr unică, tehnologii obișnuite.
- **Costuri și riscuri:** trei straturi de operat (instanțe, Redis, replici); copii diferite ale aceluiași preț pot coexista până la ≈ 35 s (L1 5 s + Redis 30 s); fără cache, capacitatea replicilor (800 RPS) lasă puțină marjă peste 720 RPS.

### Soluția B: proiecție în memorie alimentată prin broker de evenimente

Collector-ul publică fiecare preț acceptat pe un broker (de exemplu Kafka). Fiecare instanță Dashboard consumă evenimentele și ține în memorie ultimele prețuri. Citirile de preț nu ating nicio bază de date.

- **Cerințe:** QR-1 ușor de atins (citire din memorie); QR-4 posibil dacă proiecția păstrează `provider_timestamp`; QR-6 prin instanțe suplimentare. Trebuie verificat prin load test.
- **Beneficii:** latență foarte mică, fără încărcare pe store la citire, fără Redis pentru prețuri.
- **Costuri și riscuri:** broker de operat și retenție de dimensionat; o instanță nouă sau repornită trebuie să-și reconstruiască proiecția (replay) înainte să fie `ready`; instanțele pot afișa prețuri diferite pentru că consumă cu ritmuri diferite; tot trebuie păstrat un store pentru istoric, căutare și filtrare; recuperare mai complexă.

### Comparație

| Criteriu | A: replici + L1/Redis | B: proiecție din broker |
|---|---|---|
| Latență Stock price (QR-1) | Bună pe cache hit; la miss depinde de replici | Foarte bună (memorie) |
| Capacitate după pierderea unei instanțe (QR-6) | 750 RPS, instanțe fără stare | Posibilă, dar instanța nouă are nevoie de replay |
| Prospețime (QR-4) | Derivată la citire din store/cache | Derivată din proiecție |
| Recuperare după restart | Simplă: cache gol, citire din store | Complexă: replay înainte de `ready` |
| Componente noi față de Lab 3 | Redis, replici, distribuitor | Broker, proiecție, tot store-ul pentru istoric |
| Încărcare pe store | 800 RPS capacitate la cache gol | Doar scrieri de la Collector |
| Efort de operare | Mediu | Mare |

### Decizie (ADR)

| Câmp | Înregistrare |
|---|---|
| Status | Propusă (aleasă pentru review) |
| Context | Stock price este citirea dominantă (720 RPS la 3.000 de utilizatori), cu cerințe stricte de prospețime și disponibilitate 99%. Produsul este informativ și echipa este mică. |
| Decizie | **Soluția A.** |
| Alternativă | B: proiecție în memorie alimentată prin broker. |
| Motiv decisiv | Instanțele rămân fără stare și recuperarea după orice pierdere (instanță, cache, Redis) se face doar prin citire din sursa durabilă. Soluția B adaugă un broker și un mecanism de replay fără să fie necesare pentru țintele actuale. |
| Consecință negativă | Mai multe copii ale aceluiași preț (L1, Redis, replică) pot diferi până la ≈ 35 s, iar la cache gol capacitatea replicilor (800 RPS) are o marjă mică peste 720 RPS. Acceptabil pentru că prospețimea se judecă în minute, nu în secunde. |
| Când se reia decizia | Dacă la 30.000 de utilizatori (10.296 RPS) replicile și cache-ul nu mai pot ține QR-1, se reevaluează B. |

---

## 7. Riscuri și întrebări deschise

### Riscuri (cele mai importante primele)

| ID | Risc | Efect | Răspuns | Rămâne | Owner |
|---|---|---|---|---|---|
| R-1 | Dimensionarea acoperă 3.000 de utilizatori, nu 30.000 (10.296 RPS) | QR-1 și QR-2 pot cădea la nivelul maxim | Recalculează instanțe și replici pentru 10.296 RPS; load test | Până la test, nivelul maxim este neverificat | Inginer backend |
| R-2 | Cache gol la deschiderea pieței | Toate cererile ajung la replici (800 RPS) | Preîncărcare limitată; limitare a cererilor peste capacitatea sigură | Cererile peste limită primesc `Unavailable` | Inginer de platformă |
| R-3 | Furnizorul trimite date invalide sau întârziate | Prețuri `Stale` / `Unavailable` pe tot Dashboard-ul | Validare în Collector; păstrează ultima valoare validă | Utilizatorii văd `Unavailable` după 30 min | Inginer Collector |
| R-4 | Pierderea unei read replica | Capacitate 400 RPS < 720 RPS | O a treia replică (decizie de cost) | Fără ea, QR-1 nu se păstrează la această pierdere | Inginer de platformă |
| R-5 | Replica rămâne în urmă față de leader | Prețuri mai vechi decât la leader | Monitorizare lag; starea se judecă după `provider_timestamp` | Câteva secunde de decalaj | Inginer de platformă |

### Întrebări deschise

| Întrebare | Next action | Owner | Răspuns necesar |
|---|---|---|---|
| Care este nivelul real de utilizatori la lansare: 3.000 sau 30.000? | Confirmă cu clientul și alege dimensionarea | Product owner | **Înainte de acceptarea designului** (blochează decizia) |
| Un token rămâne valid când IdP este indisponibil (A-5)? | Verifică politica de expirare și cheile cache-uite | Inginer backend + securitate | Înainte de acceptarea designului |
| Cât durează cel mult o sincronizare, și ce face Collector-ul dacă nu se termină în 1 minut? | Măsoară o sincronizare pe lista completă | Inginer Collector | Înainte de implementarea Collector-ului |
| Cerem o a treia read replica pentru a păstra 720 RPS după pierderea uneia? | Estimează costul și decide | Product owner + platformă | Înainte de lansare (poate fi decis în implementare) |
| Ce regulă de limitare aplicăm când replicile sunt la capacitate? | Definește pragul și testează | Inginer backend | În implementare |
