# Tema 04 – Tracker personal de autobuz pe ESP32-C3

Student: **cristea-liviu** · topic-uri MQTT sub `ssatr/cristea-liviu/tracker/`

Utilizatorul alege în aplicația Java **linia**, **sensul**, **stația** lui și **câte minute merge pe jos** până la ea. Aplicația urmărește în timp real cel mai apropiat autobuz care încă nu a trecut de stație și trimite plăcii ETA-ul. Placa arată pe LED **când trebuie să plece** spre stație. Când urcă în autobuz, utilizatorul apasă **BOOT**, iar aplicația confirmă.

## Cuprins

1. [Arhitectura](#arhitectura)
2. [Aplicația Java](#aplicația-java)
3. [Mesajele MQTT](#mesajele-mqtt)
4. [LED-ul și butonul](#led-ul-și-butonul)
5. [Taskurile de pe placă](#taskurile-de-pe-placă)
6. [Cum se rulează](#cum-se-rulează)
7. [Test pe date reale](#test-pe-date-reale)
8. [Structura](#structura)

## Arhitectura

```mermaid
flowchart LR
    API["API REST CTP Cluj live<br/>/api/lines, /api/line"]
    X(("RabbitMQ :11156<br/>exchange fanout<br/>cluj.vehicles"))
    subgraph JAVA["Aplicația Java (aplicatie-java)"]
        SEL["Selection<br/>linie, sens, stație, mers"]
        SRC["RabbitVehicleSource<br/>coadă proprie, temporară"]
        TR["Tracker<br/>ultima poziție / vehicul<br/>ETA până la stație"]
        APP["TrackerApp<br/>raport la 5 s"]
    end
    B(("Broker MQTT<br/>:11188"))
    subgraph ESP["ESP32-C3 (esp32_tracker)"]
        LOG["task logică<br/>marja = ETA - mers"]
        LED["task LED<br/>T = 50 ms"]
        BTN["ISR BOOT<br/>+ task sporadic"]
    end

    API -- "linii, stații (o dată, la pornire)" --> SEL
    X -- "poziții vehicule (JSON)" --> SRC --> TR
    SEL --> TR --> APP
    APP -- "status: TRACK / NONE / ACK" --> B --> LOG --> LED
    BTN -- "events: BOARDED" --> B --> APP
```

**Împărțirea calculului:**

- **Aplicația Java** face tot ce are nevoie de date: încarcă liniile și stațiile din API, citește pozițiile din RabbitMQ și calculează ETA-ul.
- **Placa** face ce ține de utilizator. Primește ETA-ul și timpul de mers, calculează **marja = ETA − mers**, adică cât timp mai are utilizatorul până trebuie să plece, și alege ce arată LED-ul.

Pragurile LED-ului sunt deci pe placă (`config.h`), nu în Java. Între cele două părți circulă un mesaj text mic, la 5 s.

## Aplicația Java

### Fluxul

1. **Alegerea** (`ApiClient`, `Selection`). La pornire se cer `/api/lines` și apoi `/api/line?route_id=N`, cu cheia în headerul `X-API-Key`. În consolă se alege:
   - linia, după numărul afișat; dacă numărul nu e unic (două linii `12`), utilizatorul alege din listă;
   - sensul;
   - stația;
   - minutele de mers.
2. **Pozițiile** (`RabbitVehicleSource`). Aplicația își declară o **coadă proprie, temporară** (`queueDeclare()`: nume generat `amq.gen-...`, exclusivă, ștearsă la deconectare) și o leagă de exchange-ul fanout `cluj.vehicles`. Fanout înseamnă că fiecare coadă legată primește **toate** mesajele, deci aplicația vede toată flota. Coada comună `ctp.cluj.vehicles` **nu** este folosită: acolo mesajele s-ar împărți între colegi. Reconectarea este automată (`setAutomaticRecoveryEnabled`).
3. **Urmărirea** (`Tracker`). Din flux se păstrează doar vehiculele cu `route_id` și `trip_id` ale sensului ales. Pentru fiecare vehicul se ține ultima poziție, într-un `ConcurrentHashMap` cu cheia `id`. Poziția vine pe thread-ul RabbitMQ, iar estimarea se face pe thread-ul principal.
4. **Raportul** (`TrackerApp`). La fiecare 5 s se calculează estimarea și se publică pe MQTT. Între rapoarte, aplicația așteaptă evenimentele plăcii cu `poll(timeout)`, deci `BOARDED` este tratat imediat. La `BOARDED`, aplicația publică `ACK` și se oprește.

### Calculul ETA (`Tracker`, `RouteGeometry`)

1. Traseul sensului este aproximat prin **segmente drepte între stații consecutive**. Fiecare punct de pe traseu are o distanță de la capătul liniei, `along`, în metri. Pe câțiva km, lat/lon se transformă în metri cu o proiecție plană în jurul primei stații.
2. Fiecare vehicul se **proiectează pe cel mai apropiat segment**.
3. **Distanța rămasă** este `along(stația mea) − along(vehicul)`.
   - Între −100 m și +100 m, autobuzul este **în stație** (0 stații).
   - Sub −100 m, adică la mai mult de 100 m după stație, autobuzul **a trecut** și este ignorat.
4. **ETA** = distanța rămasă / 5 m/s − vechimea poziției, cu minimul 0. 5 m/s (~18 km/h) este viteza medie urbană, cu tot cu opririle. Vechimea se scade pentru că, de la raportare, autobuzul a mai înaintat.
5. Se alege **autobuzul cel mai apropiat** de stație dintre cele care încă vin spre ea.

### Imperfecțiunile datelor reale

| Problemă | Tratare |
|---|---|
| câmpuri lipsă (`trip_id`, `timestamp`, `route_id`, `label`) | `Vehicle.fromJson` citește cu valori implicite; fără `id` sau poziție, mesajul e ignorat |
| `trip_id` lipsă | vehiculul e ignorat, pentru că sensul nu se poate ști |
| vehicule retrase, care nu mai trimit nimic | poziții mai vechi de **180 s** sunt șterse (`STALE_S`) |
| GPS greșit, vehicul în depou | vehicule la mai mult de **300 m** de traseu sunt ignorate (`MAX_OFF_ROUTE_M`) |
| poziții vechi de zeci de secunde (flota se publică la ~20 s) | ETA-ul scade vechimea poziției |
| la pornire nu există istoric (exchange-ul nu păstrează mesaje) | imaginea flotei se adună în primul minut; până atunci se trimite `NONE` |

### Modul simulare

Cu `-Dsim=true`, aplicația nu folosește nici API-ul, nici RabbitMQ:

- `SimCatalog` oferă o linie fictivă `SIM`, cu 10 stații la ~500 m una de alta;
- `SimVehicleSource` mișcă un autobuz pe ea cu 5 m/s și raportează poziția la 5 s.

Restul lanțului (ETA, MQTT, placa, butonul) este identic cu cel pe date reale. Sistemul se poate testa astfel fără cheie API și fără cont RabbitMQ.

## Mesajele MQTT

Brokerul este `control.aut.utcluj.ro:11188`. Mesajele sunt text cu câmpuri separate prin `;`, QoS 1, fără retain.

| Topic | Direcție | Mesaj | Semnificație |
|---|---|---|---|
| `ssatr/cristea-liviu/tracker/status` | Java → placă, la 5 s | `TRACK;<stații>;<eta_s>;<mers_s>` | un autobuz vine spre stație |
| | Java → placă, la 5 s | `NONE;<mers_s>` | niciun autobuz spre stație |
| | Java → placă, o dată | `ACK` | `BOARDED` primit, urmărirea s-a încheiat |
| `ssatr/cristea-liviu/tracker/events` | placă → Java | `BOARDED;<deviceId>;<epoch_ms>` | utilizatorul a apăsat BOOT: a urcat |

Exemplu: `TRACK;3;269;60` înseamnă:
- autobuzul e la **3 stații**;
- ajunge în **269 s**;
- utilizatorul are **60 s** de mers.

Placa calculează marja 269 − 60 = **209 s**, deci LED-ul `MEDIUM`.

```mermaid
sequenceDiagram
    participant R as RabbitMQ
    participant J as Aplicația Java
    participant B as Broker MQTT
    participant E as ESP32-C3
    loop flota, la ~20 s
        R->>J: {"id":..,"route_id":..,"trip_id":..,"lat":..,"lon":..,"timestamp":..}
    end
    loop la fiecare 5 s
        J->>B: status: TRACK;3;269;60
        B->>E: TRACK;3;269;60
        Note over E: marja 209 s → LED MEDIUM
    end
    Note over E: utilizatorul apasă BOOT
    E->>B: events: BOARDED;esp32-1cc978;1796...
    B->>J: BOARDED;esp32-1cc978;1796...
    J->>B: status: ACK
    B->>E: ACK
    Note over E: 3 clipiri, apoi stins
```

## LED-ul și butonul

LED-ul albastru al plăcii (GPIO 8, aprins pe LOW) arată **marja = ETA − timpul de mers**: cât timp mai ai până trebuie să pleci spre stație.

### Când se schimbă modul

Modul se recalculează la fiecare mesaj `status`, adică la 5 s.

| Mod | Condiția | Exemplu: mers 60 s | Exemplu: mers 300 s (5 min) |
|---|---|---|---|
| `SLOW` | marja > 300 s | ETA > 360 s | ETA > 600 s |
| `MEDIUM` | 120 s < marja ≤ 300 s | 180 s < ETA ≤ 360 s | 420 s < ETA ≤ 600 s |
| `FAST` | marja ≤ 120 s, inclusiv negativă | ETA ≤ 180 s | ETA ≤ 420 s |
| `AT_STOP` | 0 stații: autobuzul la cel mult 100 m de stație | indiferent de ETA | indiferent de ETA |
| `IDLE` | `NONE`: niciun autobuz spre stație | – | – |
| `STALE` | niciun `status` timp de **60 s** cât placa urmărește | – | – |
| `ACK` | mesajul `ACK`, după `BOARDED` | – | – |

O marjă negativă înseamnă că autobuzul ajunge înainte să poți ajunge tu în stație. LED-ul rămâne pe `FAST` până când autobuzul e în stație (`AT_STOP`). După ce trece de stație cu mai mult de 100 m, aplicația urmărește următorul autobuz care vine. Dacă nu mai vine niciunul, trimite `NONE` și LED-ul se stinge (`IDLE`).

Pragurile sunt în `config.h`: `MARGIN_RELAXED_S = 300`, `MARGIN_LEAVE_S = 120`, `STALE_MS = 60000`. Distanța de 100 m este `AT_STOP_M` din `Tracker.java`.

### Cum clipește fiecare mod

Tiparul pornește de la 0 la intrarea în mod și se repetă cu perioada din tabel. Dacă un mesaj nou aduce același mod, tiparul continuă fără să se reseteze. Taskul LED are rezoluția de 50 ms.

| Mod | Perioada | Aprins | Stins | Pentru utilizator |
|---|---|---|---|---|
| `IDLE` | – | – | permanent | nu urmărește nimic / niciun autobuz |
| `SLOW` | 2000 ms | 0–100 ms | 100–2000 ms | **ai timp** |
| `MEDIUM` | 1000 ms (1 Hz) | 0–500 ms | 500–1000 ms | **pregătește-te** |
| `FAST` | 250 ms (4 Hz) | 0–125 ms | 125–250 ms | **pleacă acum** |
| `AT_STOP` | – | permanent | – | autobuzul e în stația ta |
| `STALE` | 3000 ms | 0–100 ms și 250–350 ms | restul | date vechi: aplicația oprită sau rețea căzută |
| `ACK` | o singură dată | 0–150, 300–450, 600–750 ms | de la 900 ms, permanent | urcarea confirmată |

### Butonul

Butonul **BOOT** (GPIO 9, `INPUT_PULLUP`, apăsat = LOW) înseamnă **„am urcat în autobuz”**:

- Cât timp placa urmărește, o apăsare publică `BOARDED`. Aplicația răspunde cu `ACK`, se oprește, iar LED-ul trece pe `ACK`.
- O apăsare când placa nu urmărește nimic este ignorată (`[buton] apăsare ignorată`).
- Apăsările la mai puțin de **1000 ms** de ultima acceptată (`MIN_INTERARRIVAL_MS`) sunt respinse. Asta filtrează bounce-ul contactului și apăsările duble.

## Taskurile de pe placă

```mermaid
flowchart LR
    MQ["client MQTT<br/>(task ESP-IDF)"] -- "command_received()<br/>copiază textul" --> Q1[["coada status<br/>10 × 64 B"]]
    Q1 --> LOG["task logică<br/>aperiodic, prio 3"]
    LOG -- "set_mode()" --> ST[("modul LED + tracking<br/>protejate de mutex")]
    ST --> LED["task LED<br/>periodic 50 ms, prio 4"] --> G8["GPIO 8"]
    ISR["ISR BOOT<br/>front descendent"] -- "xQueueSendFromISR" --> Q2[["coada buton<br/>10 × uint32"]]
    Q2 --> BT["task buton<br/>sporadic, prio 5"]
    ST -. "tracking?" .-> BT
    BT -- "mqtt_publish(events)" --> MQ
```

| Task | Tip | Activare | Prioritate | Ce face |
|---|---|---|---|---|
| `button_task` | sporadic | apăsare în coadă; interval minim între sosiri 1000 ms | 5 | verifică `tracking` și publică `BOARDED` |
| `led_task` | periodic | `xTaskDelayUntil`, T = 50 ms | 4 | aprinde sau stinge LED-ul după tiparul modului curent |
| `logic_task` | aperiodic | mesaj în coada status, cu timeout 1000 ms | 3 | parsează statusul, calculează marja, setează modul; la timeout verifică dacă datele au devenit vechi |
| `button_isr` | rutină de întrerupere | front descendent pe GPIO 9 | – | doar pune momentul apăsării în coadă |
| `command_received` | callback pe taskul clientului MQTT | mesaj pe `.../status` | – | doar copiază textul în coada status |

**De ce această împărțire:**

- **Decizia e separată de afișare.** Statusul vine la 5 s, dar clipirea are nevoie de timp regulat: la 4 Hz, perioada e de 250 ms. Taskul de logică decide modul, iar taskul LED periodic generează tiparul. Perioada de 50 ms e rezoluția necesară pentru cel mai scurt puls (100 ms). `xTaskDelayUntil` păstrează o grilă fixă de timp, fără derivă.
- **Taskul de logică e aperiodic**, condus de mesaje. Timeout-ul de 1 s din `xQueueReceive` îl trezește și fără mesaje, ca să observe **lipsa** lor (modul `STALE`).
- **Butonul trece prin ISR → coadă → task sporadic.** ISR-ul nu blochează, nu publică și nu scrie pe Serial: doar notează momentul apăsării. Taskul impune intervalul minim între sosiri (1 s), care face din el un task sporadic, cu încărcare mărginită.
- **Priorități.** Taskul sporadic are prioritatea cea mai mare, pentru reacția imediată la utilizator. Stă blocat aproape tot timpul și are interval minim între sosiri, deci nu poate înfometa celelalte taskuri. Taskul LED, cu perioada cea mai scurtă, are prioritate mai mare decât logica, după Rate Monotonic.
- **Starea partajată** (modul LED-ului, momentul intrării în mod și `tracking`) e protejată de un mutex, ținut doar cât se copiază câteva câmpuri.
- **`command_received()` rulează pe taskul clientului MQTT**, deci doar copiază mesajul în coadă (`xQueueSend` cu timeout 0) și nu îl prelucrează acolo.

## Cum se rulează

### Secretele (nu sunt în git)

| Fișier | Se creează din | Conține |
|---|---|---|
| `aplicatie-java/secrets.properties` | `secrets.properties.example` | `API_KEY`, `RABBIT_USER`, `RABBIT_PASS` (primite la laborator) |
| `esp32_tracker/secrets.h` | `secrets.h.example` | `WIFI_SSID`, `WIFI_PASSWORD` (rețea de 2.4 GHz) |

Ambele sunt în `.gitignore`. În Java, o variabilă de mediu cu același nume are prioritate față de fișier.

### Placa

1. Deschideți `esp32_tracker/esp32_tracker.ino` în Arduino IDE.
2. Alegeți placa **ESP32C3 Dev Module**, cu **USB CDC On Boot: Enabled**, apoi **Upload**.
3. În Serial Monitor (115200) trebuie să apară `abonat la ssatr/cristea-liviu/tracker/status`.

### Aplicația Java (Java 17+)

Din folderul `aplicatie-java/`:

```
mvn -q compile exec:java                 # date reale (API + RabbitMQ)
mvn -q compile exec:java -Dsim=true      # simulare: linie și autobuz fictive
```

Sau din IntelliJ:
- configurația `TrackerApp`;
- **Working directory** = folderul `aplicatie-java`, unde e `secrets.properties`;
- pentru simulare, **VM options** = `-Dsim=true`.

În consolă se alege:
1. linia (de exemplu `25`);
2. sensul;
3. stația;
4. minutele de mers.

Apoi aplicația raportează la fiecare 5 s:

```
[tracker] <vehicul>: <stații> stații, <distanță> m, ETA <s> s (poziție veche de <s> s)
```

## Test pe date reale

Test făcut pe 30.11.2026, seara, pe linia **<linia>**, sensul spre **<capăt>**, stația **<stația>**, cu 1 minut de mers.

**Coada proprie legată de `cluj.vehicles`** (RabbitMQ Management → Exchanges → `cluj.vehicles` → Bindings):
- coada temporară `amq.gen-avm04D0JAG58V5EzMjeK0g` a aplicației apare printre binding-urile exchange-ului fanout, lângă cozile colegilor;
- vârfurile din grafic, la ~20 s, sunt publicările flotei.

![binding RabbitMQ](docs/rabbitmq-binding.png)

**Aplicația Java:**

```
<rânduri [tracker] din consola IntelliJ>
[mqtt] eveniment de la placă: BOARDED;esp32-1cc978;<epoch_ms>
Ai urcat în <vehicul>. Urmărire încheiată.
```

**Placa (Serial Monitor):**

```
[logica] TRACK;3;269;60 -> 3 stații, ETA 269 s, mers 60 s, marja 209 s
[logica] LED: MEDIUM
<rânduri [logica] următoare>
[buton] am urcat: BOARDED;esp32-1cc978;<epoch_ms>
[logica] ACK: urcarea confirmată, urmărire încheiată
[logica] LED: ACK
```

Vehiculul raportat de aplicație a fost verificat pe harta [CTP Cluj live](https://control.aut.utcluj.ro/publictransport/): se afla pe linia aleasă și se apropia de stație, la numărul de stații afișat.

## Structura

```
solutie/
├── README.md
├── .gitignore                     secrets.properties, secrets.h
├── docs/
│   └── rabbitmq-binding.png       coada proprie legată de cluj.vehicles
├── aplicatie-java/
│   ├── pom.xml                    amqp-client, paho mqttv3, jackson
│   ├── secrets.properties.example
│   └── src/main/java/ssatr/tracker/
│       ├── TrackerApp.java        main: alegere, bucla de raportare, BOARDED -> ACK
│       ├── Config.java            adrese, topic-uri, STUDENT
│       ├── Secrets.java           citește secrets.properties (sau variabile de mediu)
│       ├── Model.java             Line, Direction, Stop (JSON din API)
│       ├── LineCatalog.java       interfață: ApiClient (API REST) / SimCatalog (simulare)
│       ├── ApiClient.java         /api/lines, /api/line, cheia în X-API-Key
│       ├── SimCatalog.java        linia fictivă SIM
│       ├── Selection.java         dialogul linie -> sens -> stație -> mers
│       ├── Vehicle.java           o poziție, din JSON-ul RabbitMQ
│       ├── VehicleSource.java     interfață: RabbitVehicleSource / SimVehicleSource
│       ├── RabbitVehicleSource.java  coadă temporară legată de cluj.vehicles
│       ├── SimVehicleSource.java  autobuzul simulat
│       ├── RouteGeometry.java     traseul ca segmente, proiecția pe traseu
│       ├── Tracker.java           ultima poziție / vehicul, estimarea ETA
│       └── MqttConnection.java    clientul MQTT (din temele 01-03)
└── esp32_tracker/
    ├── esp32_tracker.ino          taskurile, ISR-ul, logica LED-ului
    ├── tracker_types.h            StatusText, Status, LedMode, TrackerState
    ├── config.h                   broker, STUDENT, pini, perioade, praguri
    ├── connection.h/.cpp          Wi-Fi, SNTP, MQTT (din tema 03, topic "status")
    └── secrets.h.example
```
