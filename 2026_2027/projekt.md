# Instrukcja przygotowania, udokumentowania i spakowania projektu końcowego

## Projektowanie aplikacji webowych opartych o mikrousługi

- **Dotyczy:** podsumowania i oddania projektu semestralnego rozwijanego etapami w **LAB1–LAB6**
- **Forma realizacji:** indywidualnie lub w dwuosobowych parach
- **Składowe oceny projektu:** jakość i kompletność kodu źródłowego (**60 punktów**) oraz jakość i kompletność dokumentacji (**40 punktów**)
- **Wymagany artefakt do oddania:** repozytorium Git z oznaczeniem wersji końcowej (`tag`) oraz czyste archiwum `.zip` zawierające kompletny kod źródłowy, konfigurację `Docker Compose`, testy automatyczne i dokumentację z diagramami architektury

---

## 1. Wymagania zaliczeniowe i kryteria oceny projektu semestralnego

Zgodnie z sylabusem przedmiotu warunkiem zaliczenia laboratorium jest zaliczenie kolokwium oraz oddanie i obrona projektu systemu mikrousługowego budowanego na kolejnych zajęciach (weryfikacja efektów uczenia się **EK_03** oraz **EK_04**).

### Wymagany zakres komponentów w zależności od formy pracy

Każda osoba realizująca projekt musi samodzielnie zaimplementować **co najmniej dwie różne mikrousługi domenowe** oraz skonfigurować współpracę ze wszystkimi podstawowymi komponentami infrastruktury:

| Element systemu | Praca indywidualna (1 osoba) | Praca w parze (2 osoby) |
|---|---|---|
| **Mikrousługi domenowe (FastAPI)** | Minimum **2 różne mikrousługi** o odrębnych granicach odpowiedzialności (DDD) | Minimum **4 różne mikrousługi** (po **co najmniej 2 usługi na każdą osobę**, z jawnym przypisaniem autorstwa) |
| **Persystencja danych (LAB2)** | Trwała baza danych (SQLite na wolumenie Docker lub PostgreSQL) z użyciem SQLAlchemy i transakcji | Osobne bazy danych / tabele przypisane do właścicieli danych (*Database per Service*) |
| **Pamięć podręczna (LAB2)** | Wzorzec *cache-aside* w **Redis** (`TTL`, unieważnianie po zapisie, obsługa awarii `BYPASS`, nagłówek `X-Cache`) | Wzorzec *cache-aside* w **Redis** zastosowany i zweryfikowany w usługach każdego autora |
| **Rejestr usług (LAB3)** | **Eureka Server** (`:8761`), rejestracja wszystkich usług i komunikacja synchroniczna po nazwie logicznej (`do_service()`) | **Eureka Server** (`:8761`), rejestracja wszystkich usług pary i wywołania synchroniczne między usługami |
| **Wspólny punkt wejścia (LAB4)** | **API Gateway** (Spring Cloud Gateway `:8080`), jawne trasy `lb://NAZWA-USŁUGI`, `StripPrefix`, `X-Gateway` | Wspólna bramka **API Gateway** (`:8080`) kierująca ruch zewnętrzny do usług obu autorów |
| **Komunikacja asynchroniczna (LAB5)** | Broker **RabbitMQ** (`:5672` / `:15672`), trwały wymiennik i kolejka, `basic_ack`, idempotentność po `event_id` | Przepływy zdarzeniowe przez **RabbitMQ** łączące usługi w ramach choreografii (wzorzec Saga) |
| **Konteneryzacja i orkiestracja (LAB6)** | Pliki `Dockerfile`, `.dockerignore` oraz wspólny plik `compose.yaml` (`expose` vs `ports`, `healthcheck`, `volumes`) | Jeden wspólny plik `compose.yaml` uruchamiający wszystkie usługi pary oraz infrastrukturę jednym poleceniem |
| **Testy automatyczne (`pytest`)** | Testy jednostkowe/komponentowe z atrapami dla usług oraz testy integracyjne przez bramkę API Gateway | Testy jednostkowe dla usług każdego autora oraz wspólny zestaw testów integracyjnych przez bramkę |

> **Ważne:** Komponenty infrastrukturalne (`eureka-server`, `api-gateway`, `redis`, `rabbitmq`) nie są liczone jako mikrousługi domenowe wymagane w limicie „minimum 2 różne mikrousługi na osobę”.

### Tabela punktacji końcowej projektu (100 punktów)

<table>
  <thead>
    <tr>
      <th>Obszar</th>
      <th>Oceniany element projektu</th>
      <th style="text-align: right;">Maksimum</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6"><strong>Kod źródłowy<br/>(60 pkt)</strong></td>
      <td><strong>Architektura domenowa, API i reguły biznesowe (LAB1):</strong> poprawny podział odpowiedzialności (minimum 2 usługi na osobę), modele danych, walidacja (<code>422</code>), reguły biznesowe (<code>409</code>) i obsługa błędów (<code>404</code>) bez uszkodzenia stanu</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Trwałość danych i pamięć podręczna (LAB2):</strong> poprawna obsługa sesji i transakcji SQLAlchemy, wzorzec <em>cache-aside</em> w Redis z <code>TTL</code>, unieważnianie po zmianie danych (także asynchronicznej) oraz odporność na awarię cache</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Odnajdywanie usług i komunikacja synchroniczna (LAB3):</strong> poprawna rejestracja cyklu życia w Eurece, wywołania HTTP po nazwie logicznej, limity czasu i mapowanie błędów zależności (<code>404</code>, <code>502</code>, <code>503</code>)</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Wspólny punkt wejścia API Gateway (LAB4):</strong> jawna konfiguracja tras <code>lb://</code> w Spring Cloud Gateway, dopasowanie ścieżek (<code>Path</code>), przekształcenie <code>StripPrefix</code>, nagłówek diagnostyczny i brak logiki biznesowej w bramce</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Komunikacja asynchroniczna przez RabbitMQ (LAB5):</strong> publikacja trwałych zdarzeń po zatwierdzeniu zapisu, odbiór z <code>auto_ack=False</code> i jawnym <code>basic_ack</code>, idempotentność po <code>event_id</code> oraz unieważnienie cache po konsumpcji</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Konteneryzacja i testy automatyczne (LAB6):</strong> poprawne <code>Dockerfile</code> (warstwy, <em>multi-stage</em>), <code>compose.yaml</code> (<code>expose</code>, <code>healthcheck</code>, <code>depends_on</code>, trwały wolumen) oraz przechodzące testy jednostkowe i integracyjne</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td rowspan="4"><strong>Dokumentacja<br/>(40 pkt)</strong></td>
      <td><strong>Opis domeny, granic odpowiedzialności (DDD) i diagramy architektury:</strong> czytelne diagramy architektury kontenerowej oraz przepływów synchronicznych i asynchronicznych, tabela usług i właścicieli danych</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Specyfikacja kontraktów API i zdarzeń:</strong> kompletna tabela tras bramki, opis endpointów REST (przykłady JSON, kody odpowiedzi) oraz specyfikacja ładunku zdarzeń RabbitMQ</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Instrukcja uruchomienia i weryfikacji:</strong> powtarzalna procedura uruchomienia systemu w Docker Compose, wykonania testów automatycznych oraz zrzuty ekranu / logi potwierdzające działanie</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Analiza awarii, ograniczeń i źródeł dokumentacji (EK_03):</strong> zestawienie wyników eksperymentów awarii z LAB1–LAB6, wykorzystane źródła dokumentacji technicznej, podział prac i informacja o weryfikacji AI</td>
      <td style="text-align: right;">10</td>
    </tr>
    <tr>
      <td><strong>Razem</strong></td>
      <td><strong>Kod źródłowy (60 pkt) + Dokumentacja (40 pkt)</strong></td>
      <td style="text-align: right;"><strong>100</strong></td>
    </tr>
  </tbody>
</table>

### Skala ocen zgodnie z sylabusem przedmiotu

| Uzyskany wynik [%] | Ocena końcowa |
|---|---|
| 0 – 49 | niedostateczna (2,0) |
| 50 – 59 | dostateczna (3,0) |
| 60 – 69 | dostateczna plus (3,5) |
| 70 – 79 | dobra (4,0) |
| 80 – 89 | dobra plus (4,5) |
| 90 – 100 | bardzo dobra (5,0) |

---

## 2. Wizualizacja działania architektury — wymagane diagramy i ilustracje

Dokumentacja oddawanego projektu **musi zawierać czytelne schematy wizualne** wyjaśniające budowę i działanie systemu. Diagramy można przygotować na dwa sposoby (rekomendowane jest połączenie obu):

1. **Diagramy w notacji `Mermaid` umieszczone bezpośrednio w pliku `README.md`** (renderowane automatycznie przez GitHub, GitLab oraz podgląd Markdown w VS Code),
2. **Pliki graficzne `.png` lub `.svg` zapisane w katalogu `docs/img/`** (wyeksportowane z narzędzi takich jak *draw.io / diagrams.net*, *Excalidraw*, *PlantUML* lub *Mermaid Chart*) oraz osadzone w `README.md` za pomocą ścieżek względnych, np. `![Architektura systemu](docs/img/architektura-kontenerowa.png)`.

Poniżej przedstawiono cztery wzorcowe diagramy ilustrujące architekturę budowanego systemu, na których należy się wzorować, dostosowując nazwy usług, ścieżek, baz danych i zdarzeń do własnego tematu domenowego.

### Diagram 1. Architektura kontenerowa i sieciowa całego systemu (LAB1–LAB6)

Diagram przedstawia granicę sieci wewnętrznej `Docker Compose`, jedyny opublikowany punkt wejścia dla klienta (`API Gateway :8080`), odizolowane porty mikrousług (`expose`), rejestr `Eureka`, broker `RabbitMQ`, pamięć podręczną `Redis` oraz trwałe wolumeny baz danych:

<pre class="mermaid">
flowchart TB
    Client["Klient zewnętrzny na hoście<br/>(Przeglądarka / curl / pytest)"]

    subgraph HostPorts["Porty opublikowane na hoście (127.0.0.1)"]
        P8080["127.0.0.1:8080<br/>(Wejście API)"]
        P8761["127.0.0.1:8761<br/>(Panel Eureka)"]
        P15672["127.0.0.1:15672<br/>(Panel RabbitMQ)"]
    end

    Client -->|"HTTP /api/..."| P8080

    subgraph DockerNetwork["Sieć wewnętrzna Docker Compose (DNS kontenerowy)"]
        GW["api-gateway (:8080)<br/>Spring Cloud Gateway<br/>StripPrefix=1, X-Gateway: lab4"]
        EU["eureka (:8761)<br/>Eureka Server<br/>Rejestr instancji"]
        RMQ[["rabbitmq (:5672 / :15672)<br/>Exchange: pawoom.events (topic)"]]
        RD[("redis (:6379)<br/>Cache-aside (TTL, JSON)<br/>expose only")]

        subgraph DomainServices["Mikrousługi domenowe (Python + FastAPI — expose only)"]
            S1["Usługa 1: locker-service (:8101)<br/>Właściciel: paczkomaty i skrytki<br/>Konsument zdarzeń"]
            S2["Usługa 2: parcel-service (:8102)<br/>Właściciel: paczki i nadania<br/>Producent zdarzeń"]
        end

        P8080 --> GW
        P8761 -.-> EU
        P15672 -.-> RMQ

        GW -->|"1. lb://LOCKER-SERVICE<br/>GET/POST/PATCH /lockers"| S1
        GW -->|"2. lb://PARCEL-SERVICE<br/>GET/POST /parcels"| S2

        S2 -->|"3. Synchroniczne HTTP (LAB3)<br/>do_service('LOCKER-SERVICE')"| S1
        S2 -->|"4. Publikacja AMQP (LAB5)<br/>routing_key: parcel.placed"| RMQ
        RMQ -->|"5. Konsumpcja z kolejki + ACK<br/>queue: locker.parcel-events"| S1

        S1 <-->|"GET / SET / DEL klucza"| RD
        S1 -.->|"Rejestracja + heartbeat<br/>INSTANCE_HOST=locker-service"| EU
        S2 -.->|"Rejestracja + heartbeat + pobranie rejestru<br/>INSTANCE_HOST=parcel-service"| EU
        GW -.->|"Pobieranie rejestru (fetch-registry)"| EU
    end

    subgraph Volumes["Trwałe wolumeny Docker (poza cyklem życia kontenerów)"]
        V1[("Wolumen: locker_data<br/>/data/locker.db (SQLite)")]
        V2[("Wolumen: parcel_data<br/>/data/parcel.db (SQLite)")]
    end

    S1 -->|"Transakcje SQLAlchemy"| V1
    S2 -->|"Transakcje SQLAlchemy"| V2
</pre>

*(W przypadku pracy w dwuosobowej parze blok `Mikrousługi domenowe` na diagramie powinien obejmować wszystkie cztery usługi pary, np. `service-a`, `service-b`, `service-c`, `service-d`, wraz z ich powiązaniami HTTP i kolejkami RabbitMQ).*

### Diagram 2. Przepływ synchroniczny: API Gateway, Eureka, *cache-aside* w Redis i baza SQLite

Diagram sekwencji wyjaśnia, co dzieje się podczas odczytu i wywołania między usługami przez wspólny punkt wejścia (połączenie mechanizmów z LAB1, LAB2, LAB3 i LAB4):

<pre class="mermaid">
sequenceDiagram
    autonumber
    actor K as Klient HTTP
    participant G as API Gateway (:8080)
    participant E as Eureka Server (:8761)
    participant S2 as Usługa 2 (Parcel Service :8102)
    participant S1 as Usługa 1 (Locker Service :8101)
    participant R as Redis Cache (:6379)
    participant DB as Baza SQLite (/data/*.db)

    Note over G,S1: Inicjalizacja: usługi rejestrują się w Eurece, a Gateway i Usługa 2 pobierają kopię rejestru
    S1->>E: Rejestracja (LOCKER-SERVICE -> locker-service:8101)
    S2->>E: Rejestracja (PARCEL-SERVICE -> parcel-service:8102) i pobranie rejestru
    G->>E: Pobranie listy instancji (fetch-registry)

    K->>G: GET /api/delivery-check/KRK-1024
    Note over G: Dopasowanie Path=/api/delivery-check/**<br/>StripPrefix=1 -> /delivery-check/KRK-1024<br/>Rozwiązanie lb://PARCEL-SERVICE
    G->>S2: GET /delivery-check/KRK-1024
    Note over S2: Wybór adresu LOCKER-SERVICE<br/>z lokalnej kopii rejestru Eureki
    S2->>S1: GET /lockers/KRK-1024

    S1->>R: GET klucz (lab2:...:locker:KRK-1024)
    alt Cache HIT (wpis w Redis jest aktualny)
        R-->>S1: Dane JSON z pamięci podręcznej
        S1-->>S2: 200 OK + JSON (X-Cache: HIT)
    else Cache MISS (brak wpisu w Redis)
        R-->>S1: None
        S1->>DB: SELECT * FROM lockers WHERE id = 'KRK-1024'
        DB-->>S1: Rekord z bazy danych
        S1->>R: SET klucz + JSON z czasem życia TTL
        S1-->>S2: 200 OK + JSON (X-Cache: MISS)
    end

    S2-->>G: 200 OK + zagregowany wynik
    Note over G: Dołączenie nagłówka X-Gateway: lab4
    G-->>K: 200 OK + JSON (X-Gateway: lab4)
</pre>

### Diagram 3. Przepływ asynchroniczny: RabbitMQ, idempotentny konsument i unieważnienie cache

Diagram sekwencji pokazuje rozdzielenie czasowe producenta i konsumenta, rolę walidacji i transakcji przed publikacją zdarzenia oraz powód, dla którego konsument musi unieważnić klucz w Redis po aktualizacji bazy SQLite (połączenie LAB1, LAB2, LAB4 i LAB5):

<pre class="mermaid">
sequenceDiagram
    autonumber
    actor K as Klient HTTP
    participant G as API Gateway (:8080)
    participant S2 as Producent (Parcel Service :8102)
    participant RMQ as RabbitMQ (Exchange + Queue)
    participant S1 as Konsument (Locker Service :8101)
    participant DB as Baza SQLite (Usługa 1)
    participant R as Redis Cache (:6379)

    K->>G: POST /api/parcels (JSON nadania paczki)
    G->>S2: POST /parcels
    S2->>S2: 1. Walidacja Pydantic (422) i reguła biznesowa (409)
    S2->>S1: 2. Synchroniczne sprawdzenie dostępności paczkomatu (HTTP)
    S1-->>S2: 200 OK (status: online)
    S2->>S2: 3. Zapis paczki we własnej bazie i utworzenie zdarzenia (event_id)
    S2->>RMQ: 4. basic_publish(exchange='pawoom.events', routing_key='parcel.placed', Persistent)
    S2-->>G: 201 Created (zwrócenie odpowiedzi bez czekania na konsumenta)
    G-->>K: 201 Created (X-Gateway: lab4)

    Note over RMQ: Wiadomość oczekuje w trwałej kolejce<br/>locker.parcel-events (Ready: 1)

    K->>G: Wyzwolenie odbioru / pętla konsumenta
    G->>S1: POST /events/consume
    S1->>RMQ: basic_get(queue='locker.parcel-events', auto_ack=False)
    RMQ-->>S1: Dostarczenie wiadomości JSON (event_id, locker_id, parcel_id)

    alt Zdarzenie o tym event_id było już przetworzone (duplikat)
        S1->>S1: Pominięcie ponownej zmiany stanu (idempotentność)
        S1->>RMQ: basic_ack(delivery_tag)
    else Nowe zdarzenie (pierwsze dostarczenie)
        S1->>DB: BEGIN -> aktualizacja licznika + zapis event_id -> COMMIT
        DB-->>S1: Transakcja zatwierdzona
        S1->>R: DEL klucz (unieważnienie przestarzałego wpisu w cache)
        R-->>S1: Klucz usunięty
        S1->>RMQ: basic_ack(delivery_tag) — usunięcie wiadomości z kolejki
    end
    S1-->>G: 200 OK (consumed_messages: 1)
    G-->>K: 200 OK
</pre>

### Diagram 4. Granice odpowiedzialności usług (DDD) i własność danych

W dokumentacji należy również pokazać podział domeny na odrębne obszary odpowiedzialności (*Bounded Contexts*), wskazując, które obiekty domenowe i tabele danych należą do której usługi oraz dlaczego żadna usługa nie sięga bezpośrednio do cudzej bazy danych:

<pre class="mermaid">
flowchart LR
    subgraph ContextA["Obszar 1: Zarządzanie Paczkomatami (Locker Service)"]
        direction TB
        AggA["Obiekty domenowe: Locker + Compartment<br/>- id, name, city, status<br/>- compartments (S/M/L, free/reserved/occupied)<br/>- placed_parcels_count"]
        RuleA["Reguła biznesowa:<br/>dozwolone przejścia statusów skrytki"]
        StoreA[("Własna baza: locker.db<br/>+ własny prefiks w Redis")]
        AggA --- RuleA --- StoreA
    end

    subgraph ContextB["Obszar 2: Obsługa Przesyłek (Parcel Service)"]
        direction TB
        AggB["Obiekt domenowy: Parcel<br/>- id, locker_id, size<br/>- status (created/placed)<br/>- last_event_id"]
        RuleB["Reguła biznesowa:<br/>zakaz nadania do paczkomatu offline"]
        StoreB[("Własna baza: parcel.db")]
        AggB --- RuleB --- StoreB
    end

    ContextB -->|"Kontrakt synchroniczny REST:<br/>GET /lockers/{id}"| ContextA
    ContextB -.->|"Kontrakt zdarzeniowy AMQP:<br/>ParcelPlaced (event_id, locker_id)"| ContextA
</pre>

### Jak wyeksportować własne diagramy i zrzuty ekranu do katalogu `docs/img/`

Oprócz bloków `mermaid` w treści `README.md`, w katalogu `docs/img/` repozytorium warto umieścić **zrzuty ekranu potwierdzające działanie systemu** (lub wyeksportowane obrazy `.png`/`.svg` diagramów):

1. `docs/img/architektura.png` (lub `.svg`) — schemat architektury projektu wyeksportowany z edytora Mermaid / draw.io,
2. `docs/img/eureka-up.png` — zrzut ekranu panelu `http://127.0.0.1:8761/` pokazujący wszystkie usługi projektu zarejestrowane ze statusem `UP` i nazwami kontenerowymi,
3. `docs/img/rabbitmq-queues.png` — zrzut ekranu panelu `http://127.0.0.1:15672/#/queues` pokazujący trwałą kolejkę i przepływ wiadomości,
4. `docs/img/docker-ps-pytest.png` — zrzut terminala pokazujący wynik `docker compose ps` (wszystkie kontenery `Up` / `healthy`) oraz wynik `pytest` (`passed`).

Obrazy należy dołączać do pliku `README.md` zawsze za pomocą **ścieżek względnych** (aby wyświetlały się poprawnie na każdym komputerze po rozpakowaniu archiwum ZIP):

```markdown
![Widok zarejestrowanych usług w panelu Eureka](docs/img/eureka-up.png)
```

Nie należy używać bezwzględnych ścieżek z dysku lokalnego (np. `C:\Users\...`), ponieważ takie obrazy nie wyświetlą się u osoby sprawdzającej projekt.

---

## 3. Wzorcowa struktura dokumentacji końcowej projektu (`README.md`)

Główny plik `README.md` w korzeniu repozytorium stanowi wizytówkę i przewodnik po całym projekcie (oceniany na **40 punktów**). Powinien być napisany w sposób przejrzysty, bez potocznego słownictwa, i zawierać poniższe sekcje:

```markdown
# [Nazwa Projektu] — System mikrousługowy

## 1. Autorzy i podział odpowiedzialności
- **Autor 1 (Imię i Nazwisko, nr albumu):**
  - Mikrousługa 1: `<nazwa-uslugi-1>` — odpowiedzialność biznesowa, własne dane (obiekty domenowe), endpointy
  - Mikrousługa 2: `<nazwa-uslugi-2>` — odpowiedzialność biznesowa, własne dane (obiekty domenowe), endpointy
  - Wkład w infrastrukturę i testy: ...
- **Autor 2 (Imię i Nazwisko, nr albumu — w przypadku pracy w parze):**
  - Mikrousługa 3: `<nazwa-uslugi-3>` — odpowiedzialność biznesowa, własne dane (obiekty domenowe), endpointy
  - Mikrousługa 4: `<nazwa-uslugi-4>` — odpowiedzialność biznesowa, własne dane (obiekty domenowe), endpointy
  - Wkład w infrastrukturę i testy: ...

## 2. Opis domeny biznesowej i granice kontekstów (DDD)
- Problem biznesowy rozwiązywany przez system: ...
- Słownik pojęć domenowych (Ubiquitous Language): ...
- Tabela wszystkich mikrousług, ich właścicieli danych, baz danych i reguł biznesowych: ...
- Diagram granic kontekstów (DDD): ...

## 3. Architektura systemu i konfiguracja kontenerowa (LAB1–LAB6)
- Diagram architektury kontenerowej (API Gateway, Eureka, mikrousługi, Redis, RabbitMQ, wolumeny): ...
- Tabela kontenerów w `compose.yaml` (obrazy, porty wewnętrzne `expose`, porty opublikowane `ports`, zmienne środowiskowe, wolumeny): ...
- Uzasadnienie izolacji sieciowej, wysokiej spójności i luźnego sprzężenia: ...

## 4. Kontrakty komunikacji synchronicznej (API Gateway + REST + Eureka)
- Tabela tras w API Gateway (`:8080/api/...` -> `lb://NAZWA-USŁUGI` -> ścieżka wewnętrzna po `StripPrefix`): ...
- Specyfikacja endpointów każdej mikrousługi (metoda, ścieżka, przykładowy JSON żądania i odpowiedzi, kody sukcesu i błędów `404`, `409`, `422`, `502`, `503`): ...
- Opis działania pamięci podręcznej Redis (*cache-aside*, klucz, `TTL`, unieważnianie, nagłówek `X-Cache`): ...
- Diagram sekwencji przepływu synchronicznego: ...

## 5. Kontrakty komunikacji asynchronicznej (RabbitMQ + Saga)
- Opis przepływu zdarzeniowego (producent, wymiennik `exchange`, klucz routingu `routing_key`, kolejka `queue`, konsument): ...
- Przykładowy ładunek JSON zdarzenia domenowego (`event_id`, `event_type`, dane zasobu, `occurred_at`): ...
- Sposób zapewnienia potwierdzeń `ACK`/`NACK`, idempotentności po `event_id` oraz unieważnienia cache Redis po odebraniu zdarzenia: ...
- Diagram sekwencji przepływu asynchronicznego: ...

## 6. Instrukcja uruchomienia, testowania i zatrzymania systemu
- Wymagania wstępne (Docker Desktop, Python 3.12+ dla testów z hosta): ...
- Polecenie uruchomienia całego systemu:
  `docker compose up --build -d`
- Przykładowe zapytania `curl.exe` weryfikujące przepływ synchroniczny i asynchroniczny przez bramkę (`http://127.0.0.1:8080/api/...`): ...
- Polecenia uruchomienia testów jednostkowych (z atrapami) oraz testów integracyjnych przez bramkę: ...
- Polecenia zatrzymania środowiska (`docker compose down` oraz `docker compose down -v`): ...

## 7. Wyniki weryfikacji i eksperymentów awarii (LAB1–LAB6)
- Zbiorcza tabela przeprowadzonych eksperymentów (trwałość bazy na wolumenie po `down`/`up`, `MISS` -> `HIT` i awaria Redis, zatrzymanie usługi zależnej `503`, brak trasy vs brak zasobu `404`, buforowanie w RabbitMQ przy wyłączonym konsumencie, duplikat `event_id`, izolacja portów `expose`): ...
- Zrzuty ekranu potwierdzające działanie (`docs/img/...`): ...

## 8. Wykorzystana dokumentacja techniczna (EK_03) oraz deklaracja AI
- Zestawienie wykorzystanych źródeł oficjalnej dokumentacji (FastAPI, SQLAlchemy, Redis, Eureka, Spring Cloud Gateway, RabbitMQ/Pika, Docker): ...
- Informacja o zakresie wykorzystania narzędzi AI i sposobie weryfikacji kodu (albo „nie korzystano”): ...
```

---

## 4. Struktura katalogów projektu i przygotowanie paczki ZIP do oddania

### Zalecana organizacja plików w repozytorium projektu

Przed spakowaniem projektu należy upewnić się, że drzewo katalogów jest uporządkowane i zawiera wszystkie pliki potrzebne do zbudowania kontenerów oraz uruchomienia testów:

```text
projekt-mikrouslugi/
├── compose.yaml                    # Główny plik uruchamiający cały system (LAB6)
├── README.md                       # Kompletna dokumentacja końcowa projektu (LAB1–LAB6)
├── .gitignore                      # Wykluczenia dla Git (.venv, target, *.db, __pycache__)
├── docs/
│   └── img/                        # Zrzuty ekranu i wyeksportowane diagramy architektury
│       ├── architektura.png
│       ├── eureka-up.png
│       └── rabbitmq-queues.png
├── eureka-server/                  # Serwer rejestru Eureka z własnym Dockerfile (LAB3/LAB6)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/...
├── gateway/                        # Bramka Spring Cloud Gateway z Dockerfile (LAB4/LAB6)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/main/resources/application.yml
├── service-a/                      # Pierwsza mikrousługa domenowa (LAB1–LAB6)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── db_models.py
│   │   ├── database.py
│   │   ├── repository.py
│   │   ├── cache.py
│   │   └── messaging.py
│   └── tests/                      # Izolowane testy jednostkowe usługi A (LAB1–LAB5)
├── service-b/                      # Druga mikrousługa domenowa (LAB3–LAB6)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── requirements.txt
│   ├── app/...
│   └── tests/                      # Izolowane testy jednostkowe usługi B
├── (service-c/, service-d/)        # Kolejne mikrousługi (wymagane przy pracy w parze)
└── tests/
    ├── requirements.txt            # Zależności klienta testów integracyjnych (pytest, httpx)
    └── integration/                # Testy integracyjne wywołujące system przez bramkę :8080
        └── test_system_integration.py
```

### Czego bezwzględnie NIE należy umieszczać w paczce ZIP

Archiwum oddawanego projektu zawiera wyłącznie kod źródłowy, pliki konfiguracyjne i dokumentację. **Przed utworzeniem archiwum `.zip` należy wykluczyć lub usunąć:**

- katalogi środowisk wirtualnych Pythona (`.venv/`, `venv/`, `env/`),
- katalogi kompilacji Mavena (`gateway/target/`, `eureka-server/target/`),
- pamięć podręczną Pythona i Pytesta (`__pycache__/`, `.pytest_cache/`, `*.pyc`),
- lokalne pliki baz danych SQLite z okresu programowania (`*.db`, `*.sqlite3`, `*.db-journal`, `*.db-wal`),
- lokalne pliki środowiskowe zawierające prywatne hasła lub klucze (`.env`),
- katalogi tymczasowe edytorów (`.vscode/`, `.idea/`).

Poprawnie przygotowana paczka `.zip` z kodem projektu i zrzutami ekranu powinna zajmować **od kilkuset kilobajtów do kilku megabajtów** (dołączenie katalogów `.venv/` oraz `target/` niepotrzebnie powiększa archiwum do kilkuset megabajtów i utrudnia weryfikację).

### Krok 1. Weryfikacja „czystego uruchomienia” przed spakowaniem

Przed wygenerowaniem paczki końcowej należy przetestować pełne przebudowanie i uruchomienie systemu od zera:

```powershell
# 1. Zatrzymanie kontenerów i usunięcie starych wolumenów testowych:
docker compose down -v

# 2. Zbudowanie obrazów i uruchomienie całego systemu jednym poleceniem:
docker compose up --build -d

# 3. Sprawdzenie, czy wszystkie kontenery mają status Up / (healthy):
docker compose ps

# 4. Uruchomienie testów jednostkowych oraz testów integracyjnych przez bramkę (:8080):
.\.venv\Scripts\python.exe -m pytest -q

# 5. Zatrzymanie kontenerów przed spakowaniem plików:
docker compose down
```

### Krok 2. Utworzenie czystego archiwum ZIP do oddania (PowerShell / Git)

Nazwę pliku archiwum należy utworzyć według schematu:
- dla pracy indywidualnej: `projekt-<nr_albumu>-<nazwisko>.zip` (np. `projekt-123456-kowalski.zip`),
- dla pracy w parze: `projekt-<nr_albumu1>-<nazwisko1>-<nr_albumu2>-<nazwisko2>.zip`.

Archiwum można wygenerować jednym z dwóch poniższych sposobów:

#### Sposób A (rekomendowany) — wygenerowanie paczki przez `git archive`

Jeżeli wszystkie pliki projektu (wraz z `README.md` oraz `docs/img/`) zostały zatwierdzone w repozytorium Git, a plik `.gitignore` poprawnie wyklucza `.venv/`, `target/` i `*.db`, polecenie `git archive` automatycznie utworzy czyste archiwum zawierające wyłącznie pliki śledzone przez Git:

```powershell
git status
git add .
git commit -m "docs(final): kompletna dokumentacja i gotowy projekt semestralny"
git tag final
git push origin HEAD
git push origin refs/tags/final

# Utworzenie czystego archiwum ZIP w katalogu nadrzędnym:
git archive --format=zip --output="../projekt-123456-kowalski.zip" final
```

#### Sposób B — oczyszczenie katalogów roboczych i spakowanie przez `Compress-Archive`

Jeżeli archiwum tworzone jest bezpośrednio z folderu na dysku w systemie Windows, przed spakowaniem należy usunąć katalogi tymczasowe i artefakty budowania:

```powershell
# 1. Usunięcie katalogów środowisk wirtualnych, cache i artefaktów budowania wewnątrz projektu:
Get-ChildItem -Path . -Include .venv,venv,__pycache__,.pytest_cache,target -Recurse -Directory -Force | Remove-Item -Recurse -Force
Get-ChildItem -Path . -Include *.db,*.sqlite3,*.pyc -Recurse -File -Force | Remove-Item -Force

# 2. Sprawdzenie, czy w katalogu pozostały wyłącznie czyste pliki projektu:
Get-ChildItem -Force

# 3. Spakowanie zawartości projektu do pliku ZIP w katalogu nadrzędnym:
Compress-Archive -Path .\* -DestinationPath ..\projekt-123456-kowalski.zip -Force
```

---

## 5. Lista kontrolna (checklista) przed oddaniem projektu

Przed przesłaniem archiwum `.zip` oraz linku do repozytorium prowadzącemu należy zweryfikować wszystkie poniższe punkty:

- [ ] **Liczba mikrousług domenowych:** w projekcie zaimplementowano co najmniej **2 różne mikrousługi na osobę** (minimum 2 usługi przy pracy indywidualnej, minimum 4 usługi przy pracy w parze).
- [ ] **Komplet komponentów infrastruktury:** w `compose.yaml` skonfigurowano i połączono: `eureka-server`, `api-gateway`, `redis`, `rabbitmq` oraz wszystkie mikrousługi domenowe z trwałymi wolumenami baz danych.
- [ ] **Uruchomienie jednym poleceniem:** po rozpakowaniu utworzonego pliku `.zip` do nowego, pustego folderu polecenie `docker compose up --build -d` buduje obrazy i uruchamia wszystkie kontenery bez ręcznego edytowania kodu.
- [ ] **Izolacja sieciowa i trwałość danych:** klient zewnętrzny komunikuje się z systemem przez port bramki (`127.0.0.1:8080`), porty mikrousług są ukryte (`expose`), a dane zapisane w bazie przetrwają `docker compose down` i `docker compose up -d`.
- [ ] **Testy automatyczne:** w projekcie znajdują się i przechodzą zarówno izolowane testy jednostkowe z atrapami (`MemoryRedis`, `FakeEurekaClient`, `InMemoryEventBroker`), jak i testy integracyjne wywołujące uruchomione kontenery przez bramkę API Gateway.
- [ ] **Diagramy i zrzuty ekranu w dokumentacji:** główny plik `README.md` zawiera diagramy architektury i przepływów (Mermaid i/lub obrazy w `docs/img/`) oraz zrzuty ekranu potwierdzające działanie systemu.
- [ ] **Czystość paczki ZIP:** w archiwum `.zip` nie ma katalogów `.venv/`, `target/`, `__pycache__/` ani lokalnych plików `*.db`.
