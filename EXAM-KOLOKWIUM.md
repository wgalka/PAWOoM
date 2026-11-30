# Kolokwium praktyczne — Projektowanie aplikacji webowych opartych o mikrousługi

**Zakres:** LAB1–LAB6  
**Weryfikowane efekty:** głównie **EK_03** i **EK_04** (praktyczna implementacja, konfiguracja i integracja komponentów systemu) oraz w powiązaniu z nimi **EK_01**, **EK_02** i **EK_05** (pojęcia architektoniczne, dobór narzędzi i analiza ograniczeń).  
**Forma odpowiedzi:** każde pytanie wymaga zwięzłej odpowiedzi w **1–2 zdaniach** albo **krótkiej liście punktowej** (np. zalety/wady lub krótkie zestawienie). Odpowiedzi można odnosić do własnego projektu laboratoryjnego lub systemu paczkomatów.

---

## Punktacja i struktura 6 rozłącznych grup (60 unikalnych pytań)

- **Pula pytań:** **60 unikalnych pytań** podzielonych na **6 całkowicie rozłącznych grup (`Grupa A` – `Grupa F`)** — żadne pytanie nie powtarza się między grupami.
- **Równoważność grup:** w każdej grupie numer pytania (`1`–`10`) odpowiada temu samemu zagadnieniu laboratoryjnemu i tym samym efektom uczenia się.
- **Skala dla pojedynczego pytania (0–2 pkt):**
  - `0 pkt` — odpowiedź błędna lub brak wskazania sedna mechanizmu.
  - `1 pkt` — odpowiedź częściowa (np. poprawne rozpoznanie pojęcia bez odniesienia do zachowania systemu lub podanie połowy wymaganych punktów).
  - `2 pkt` — zwięzła, poprawna odpowiedź (1–2 zdania lub lista) trafnie łącząca pojęcie z działaniem systemu.
- **Każda grupa (A–F):** **10 pytań**, maksymalnie **20 punktów**, próg zaliczenia **10 punktów (50%)**, orientacyjny czas: **25–30 minut**.

### Matryca zagadnień dla numerów pytań 1–10 w każdej grupie

| Nr pytania w grupie | Zagadnienie praktyczne i weryfikowane pojęcia | Etap | Efekty główne | Efekty powiązane |
|---|---|---|---|---|
| **1** | Mikrousługa vs moduł, monolit, modularny monolit, granice odpowiedzialności i własność danych | LAB1 | EK_04 | EK_01 |
| **2** | Projektowanie API HTTP, walidacja wejścia a reguły biznesowe (`422`, `404`, `409`) | LAB1 | EK_03 | EK_01 |
| **3** | Pamięć procesu vs SQLite vs Redis, wzorzec `cache-aside`, `TTL`, unieważnianie i awaria cache | LAB2 | EK_03, EK_04 | EK_02, EK_05 |
| **4** | Rejestracja i odnajdywanie usług w Eurece, nazwa logiczna vs instancja, `heartbeat`, `timeout` | LAB3 | EK_04, EK_03 | EK_02, EK_05 |
| **5** | Przekierowanie tras w API Gateway (`StripPrefix`, `lb://`), diagnostyka błędów i wzorzec BFF | LAB4 | EK_04, EK_03 | EK_01, EK_02 |
| **6** | Dobór komunikacji synchronicznej (HTTP) i asynchronicznej (RabbitMQ), routing w modelu AMQP | LAB5 | EK_04 | EK_01, EK_02 |
| **7** | Spójność ostateczna, potwierdzenia `ACK`, idempotentność (`event_id`), Outbox i wzorzec Saga | LAB5 | EK_03, EK_04 | EK_01, EK_05 |
| **8** | Ewolucja kontraktu, prawo Postela, `cohesion`/`coupling`, pułapka DRY i monolit rozproszony | LAB5, LAB6 | EK_03, EK_04 | EK_01 |
| **9** | Budowanie obrazów, sieć Docker Compose, `ports` vs `expose`, wolumeny SQLite i `healthcheck` | LAB6 | EK_04, EK_03 | EK_02 |
| **10** | VM vs kontenery, `IaaS`–`SaaS`, Kubernetes, migracja *Strangler Fig*, `Monorepo`/`Multirepo`, `CI/CD` | LAB6 | EK_04 | EK_01, EK_02 |

---

## Arkusze pytań dla studentów (Grupy A–F)

### Grupa A
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. Czym uruchomieniowo różni się mikrousługa od modułu w modularnym monolicie? Należy wymienić w punktach po 2 zalety i 2 wady wydzielenia modułu do osobnej mikrousługi.
2. Należy podać w trzech krótkich punktach po jednym przykładzie sytuacji w API usługi, w której należy zwrócić kod `422`, `404` oraz `409`.
3. W usłudze ze wzorcem `cache-aside` aktualizacja rekordu w bazie powiodła się, ale usunięcie starego wpisu w Redis zwróciło błąd. Jaki skutek zauważy klient przy kolejnym odczycie `GET` i jaką rolę pełni wtedy `TTL`?
4. Czym w rejestrze Eureka różni się nazwa logiczna usługi od adresu instancji oraz do czego służy wysyłany cyklicznie sygnał `heartbeat`?
5. Klient wysyła `GET /api/lockers/5` do bramki skonfigurowanej z trasą `/api/lockers/**`, filtrem `StripPrefix=1` i celem `lb://LOCKER-SERVICE`. Jaką ścieżkę otrzyma mikrousługa i jak odróżnić kod `404` zwrócony przez samą bramkę od `404` z mikrousługi?
6. W systemie należy: (a) sprawdzić przed utworzeniem przesyłki, czy docelowy paczkomat jest dostępny, (b) dopisać zdarzenie do historii przesyłki. Należy wskazać w dwóch punktach, który mechanizm (HTTP czy RabbitMQ) wybrać do każdego zadania i jak zachowa się operacja przy wyłączonym odbiorcy.
7. Konsument RabbitMQ zapisał zmianę w bazie, lecz uległ awarii przed wysłaniem potwierdzenia `ACK`. Co zrobi broker i jak za pomocą identyfikatora `event_id` zapobiec podwójnemu skutkowi operacji?
8. Producent zaczął dołączać nowe pole `priority` do publikowanego komunikatu JSON, zanim zaktualizowano konsumenta. Jak należy skonfigurować odczyt danych u konsumenta zgodnie z prawem Postela, aby usługa nie odrzucała nowych wiadomości?
9. Należy odpowiedzieć po 1 zdaniu w dwóch punktach: (a) czym zastąpić adres `localhost` w połączeniach między kontenerami i dlaczego, (b) czym różni się dyrektywa `ports` od `expose` w `compose.yaml`.
10. Należy wskazać w 1 zdaniu główną różnicę między maszyną wirtualną (VM) a kontenerem oraz uporządkować modele `IaaS`, `CaaS`, `PaaS` i `SaaS` od największej do najmniejszej odpowiedzialności administracyjnej zespołu.

---

### Grupa B
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. Dlaczego w poprawnie zaprojektowanym systemie usługa paczek komunikuje się z usługą skrytek przez jej API, zamiast odczytywać lub modyfikować bezpośrednio jej tabele w bazie danych?
2. Dlaczego regułę biznesową (np. zakaz przejścia skrytki ze stanu `free` od razu na `occupied`) trzeba weryfikować w kodzie mikrousługi, nawet jeśli sprawdza ją już formularz w interfejsie użytkownika?
3. Należy wskazać w trzech krótkich punktach rolę oraz zachowanie po restarcie samej aplikacji dla: słownika w pamięci procesu, bazy danych (SQLite) i pamięci podręcznej (Redis).
4. Dlaczego bezpośrednio po wyłączeniu jednej z instancji usługi żądania HTTP mogą nadal do niej trafiać i jak zabezpieczyć usługę wywołującą przed zawieszeniem?
5. Kiedy zamiast jednej wspólnej bramki API Gateway warto zastosować wzorzec BFF (*Backend for Frontend*)? Należy podać 1 zdanie wyjaśnienia oraz po 1 zalecie i 1 wadzie BFF.
6. Należy wskazać w czterech krótkich punktach rolę elementów w RabbitMQ na drodze wiadomości od producenta do konsumenta: `Exchange`, `Routing Key`, `Binding` oraz `Queue`.
7. Czym różni się choreografia od orkiestracji podczas realizacji wieloetapowego procesu rozproszonego (wzorzec Saga)? Należy podać 1 zdanie różnicy oraz po 1 zalecie obu podejść.
8. Kiedy system mikrousług staje się antywzorcem „monolitu rozproszonego” (*distributed monolith*) i dlaczego współdzielenie jednej biblioteki modeli domenowych między usługami (pułapka DRY) temu sprzyja?
9. Dlaczego aplikacja Python/FastAPI wewnątrz kontenera musi nasłuchiwać na `0.0.0.0` zamiast `127.0.0.1` oraz jaki adres hosta (`INSTANCE_HOST`) musi zgłaszać do Eureki w sieci Docker Compose?
10. Jakie obiekty w Kubernetes odpowiadają definicji uruchamianej usługi aplikacyjnej oraz jej stałej nazwie sieciowej z `Docker Compose`? Należy krótko wskazać ich rolę.

---

### Grupa C
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. W jakiej sytuacji dla nowego projektu webowego lepszym wyborem na start będzie **modularny monolit** niż od razu podział na kilka mikrousług? Należy podać w punktach 2 argumenty praktyczne.
2. Klient wysłał do API żądanie zmiany statusu zasobu, które naruszyło regułę biznesową (`409`). Co musi wydarzyć się ze stanem danych w usłudze oraz jakie efekty uboczne nie mogą wtedy wystąpić?
3. Jak należy zaimplementować obsługę endpointu odczytu `GET` w mikrousłudze, aby awaria serwera Redis nie blokowała działania systemu?
4. Czy wywołanie biznesowe `GET /lockers/10` z `parcel-service` do `locker-service` przechodzi fizycznie przez serwer Eureka? Należy wyjaśnić w 1–2 zdaniach właściwą rolę Eureki w tym wywołaniu.
5. Dlaczego reguły walidacji domenowej (np. sprawdzanie, czy dana skrytka może zmienić stan) nie powinny być przenoszone z mikrousług do konfiguracji lub kodu bramki API Gateway?
6. Czym różni się podłączenie dwóch instancji tej samej usługi do **jednej wspólnej kolejki** RabbitMQ od podłączenia dwóch różnych usług do **dwóch osobnych kolejek** powiązanych z tym samym `Exchange`, gdy obie kolejki mają powiązanie pasujące do tego zdarzenia?
7. Na czym polega spójność ostateczna (*eventual consistency*) w momencie publikacji zdarzenia `parcel.created` z usługi paczek do usługi historii przez RabbitMQ?
8. W usłudze trzeba zmienić nazwę wymaganego pola w odpowiedzi JSON (np. z `locker_code` na `box_id`), z którego korzysta już inna usługa. Jak przeprowadzić taką zmianę kontraktu bez zatrzymywania całego systemu?
9. Czym różni się samo uruchomienie kontenera bazy lub brokera od jego gotowości do pracy i jak w `compose.yaml` wstrzymać start mikrousługi do czasu pełnej gotowości zależności?
10. Należy wyjaśnić w 1 zdaniu, jak API Gateway pomaga wydzielić mikrousługę z monolitu wzorcem *Strangler Fig*, oraz wskazać, dlaczego takie podejście jest bezpieczniejsze niż przepisanie systemu od zera.

---

### Grupa D
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. Dwie mikrousługi korzystają ze wspólnej bazy SQLite i nawzajem modyfikują swoje tabele. Należy wymienić w punktach 2 problemy praktyczne, które wywoła takie rozwiązanie podczas rozwoju i wdrażania systemu.
2. Czym w API REST różni się błąd walidacji danych wejściowych (`422` / `400`) od błędu naruszenia reguły biznesowej (`409`)? Należy podać po 1 przykładzie obu sytuacji dla tego samego endpointu.
3. Należy opisać w dwóch krótkich punktach różnicę przebiegu odczytu `GET /lockers/1` we wzorcu `cache-aside` podczas trafienia (`HIT`) oraz braku wpisu (`MISS`) w Redis.
4. Uruchomiono dwie kopie `locker-service` na różnych portach i zarejestrowano je w Eurece pod tą samą nazwą logiczną `LOCKER-SERVICE`. Co daje taki układ w systemie i dlaczego nie spełnia on wymogu projektowego posiadania dwóch różnych mikrousług?
5. Co oznacza zapis `uri: lb://PARCEL-SERVICE` w konfiguracji trasy Spring Cloud Gateway i jaki kod błędu otrzyma klient zewnętrzny, gdy w Eurece nie ma żadnej działającej instancji tej usługi?
6. Producent opublikował wiadomość do `Exchange` z kluczem `parcel.created`, nie otrzymując błędu, ale żaden konsument jej nie odebrał i w kolejkach widnieje `0` wiadomości. Jaka jest najbardziej prawdopodobna przyczyna w konfiguracji AMQP?
7. Dlaczego konsument RabbitMQ nie powinien wysyłać potwierdzenia `basic_ack` na samym początku odbioru wiadomości (przed zapisaniem wyniku operacji do własnej bazy danych)?
8. Co oznaczają pojęcia wysokiej spójności wewnętrznej (*high cohesion*) i luźnego sprzężenia (*loose coupling*) na przykładzie podziału systemu na mikrousługi?
9. Jak w `compose.yaml` zachować plik bazy SQLite poza cyklem życia pojedynczego kontenera oraz czym różni się skutek polecenia `docker compose down` od `docker compose down -v`?
10. Czym różni się organizacja kodu w modelu `Monorepo` od `Multirepo` oraz jaka jest po 1 zalecie i 1 wadzie `Monorepo` w projekcie złożonym z kilku mikrousług?

---

### Grupa E
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. Na jakiej podstawie należy wyznaczać granice odpowiedzialności między dwiema mikrousługami (np. `locker-service` i `parcel-service`), aby ograniczyć liczbę synchronicznych wywołań sieciowych między nimi?
2. Dlaczego zwracanie kodu `200 OK` z komunikatem błędu w JSON albo kodu `500` dla niepoprawnych danych klienta utrudnia integrację usług i monitoring w API Gateway?
3. Podczas przenoszenia danych usługi ze słownika w pamięci do bazy SQLite (LAB1 → LAB2) należy wskazać w dwóch punktach: co zmienia się wewnątrz usługi, a co musi pozostać niezmienione dla klienta API.
4. Instancja usługi widnieje w panelu Eureki ze statusem `UP`, ale wywołanie HTTP z innej usługi kończy się błędem połączenia. Należy wymienić w punktach 2 możliwe przyczyny techniczne takiej sytuacji.
5. Należy wymienić w punktach 2 zadania należące do odpowiedzialności bramki API Gateway oraz 2 zadania, które muszą pozostać w mikrousługach domenowych.
6. Należy wymienić w punktach po 1 głównej zalecie i 1 głównej wadzie zastąpienia bezpośredniego wywołania HTTP komunikacją asynchroniczną przez broker RabbitMQ.
7. Usługa zatwierdziła nową paczkę w bazie (`commit`), ale uległa awarii ułamek sekundy przed wysłaniem zdarzenia do RabbitMQ. Jaki problem spójności powstał i jak w 1 zdaniu rozwiązuje go wzorzec *Transactional Outbox*?
8. Należy wskazać w dwóch punktach: jaki rodzaj kodu można bezpiecznie współdzielić między mikrousługami, a jakiego kodu nie należy umieszczać we wspólnej bibliotece ze względu na pułapkę DRY.
9. Jaką korzyść daje budowanie wieloetapowe (*multi-stage build*) w `Dockerfile` (np. osobny etap Mavena i osobny obraz JRE dla bramki API Gateway) oraz jaką rolę pełni plik `.dockerignore`?
10. Jaką rolę pełni automatyczny potok `CI/CD` w architekturze mikrousługowej? Należy wymienić 2 kroki weryfikacyjne, które powinny wykonać się automatycznie przed wdrożeniem obrazu kontenera.

---

### Grupa F
*Na każde pytanie należy odpowiedzieć zwięźle (maks. 1–2 zdania lub krótka lista punktowa). Za każde pytanie można uzyskać 0–2 pkt (razem 20 pkt).*

1. Co różni klasyczny monolit o silnie splątanym kodzie od **modularnego monolitu** i dlaczego modularny monolit ułatwia ewentualne późniejsze wydzielenie mikrousługi?
2. W jakim przypadku operacja `PATCH` lub `DELETE` w API mikrousługi powinna zwrócić kod `404`, a w jakim `409`? Należy wskazać różnicę w dwóch krótkich punktach.
3. Dlaczego podczas aktualizacji zasobu (`PATCH`) należy najpierw zatwierdzić zmianę w bazie SQLite, a dopiero potem usunąć wpis w Redis (zamiast aktualizować wyłącznie sam Redis)?
4. Jakie 3 podstawowe informacje instancja mikrousługi przekazuje do serwera Eureka przy starcie i dlaczego wpisywanie adresów IP usług na stałe w kodzie utrudnia skalowanie?
5. W bramce skonfigurowano trasę `Path=/api/v1/parcels/**`, ale omyłkowo ustawiono `StripPrefix=1` zamiast `StripPrefix=2` dla usługi wystawiającej endpoint `/parcels`. Jaką ścieżkę otrzyma usługa dla żądania `GET /api/v1/parcels/7` i jakim kodem HTTP się to zakończy?
6. Usługa `parcel-service` wywołuje synchronicznie `locker-service` przez HTTP, a po zapisie paczki publikuje zdarzenie do RabbitMQ. Która awaria zablokuje utworzenie paczki: wyłączenie konsumenta historii czy wyłączenie `locker-service`? Należy uzasadnić w 1–2 zdaniach.
7. We wzorcu Saga płatność w kolejnym kroku procesu zakończyła się odmową po wcześniejszym zarezerwowaniu skrytki w innej usłudze. Dlaczego nie można cofnąć rezerwacji zwykłym `ROLLBACK` bazy danych i jaki mechanizm stosuje się w zamian?
8. Dlaczego testy jednostkowe z atrapami (*mocks*) nie wykryją niezgodności kontraktu JSON między dwiema niezależnie rozwijanymi usługami i jaki rodzaj testu pozwala to zweryfikować?
9. Które komponenty projektu mikrousługowego należy w `compose.yaml` wystawić na hosta przez `ports`, a które pozostawić wyłącznie w sieci wewnętrznej kontenerów i dlaczego?
10. Czym z perspektywy zespołu programistycznego różni się wdrożenie mikrousług na klastrze `CaaS` (np. Kubernetes) od wdrożenia w modelu `PaaS`? Należy wskazać po 1 zalecie każdego z tych dwóch modeli.

---

## Klucz odpowiedzi dla prowadzącego (Grupy A–F)

### Klucz — Grupa A
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy A (A1–A10)</summary>

- **A1:** Moduł działa w tym samym procesie i jest wdrażany razem z całą aplikacją, a mikrousługa jest osobnym procesem komunikującym się przez sieć i wdrażanym niezależnie. **Zalety:** niezależne wdrożenia; selektywne skalowanie wybranej usługi. **Wady:** opóźnienia i błędy sieciowe; trudniejsza spójność danych i utrzymanie.
- **A2:** `422` — niepoprawny typ lub wartość spoza dozwolonej listy (np. status `xyz`); `404` — brak obiektu o podanym ID w bazie; `409` — obiekt istnieje, ale operacja narusza regułę biznesową (np. próba przejścia skrytki ze stanu `free` od razu na `occupied` z pominięciem rezerwacji).
- **A3:** Jeżeli Redis nadal nie odpowiada, aplikacja pominie cache (`BYPASS`) i odczyta aktualną wartość z bazy SQLite; jeżeli jednak Redis odpowiada ze starym wpisem, klient trafi na `HIT` i może widzieć starą wartość. Parametr `TTL` ogranicza czas życia starego wpisu, wymuszając po wygaśnięciu ponowne pobranie danych z bazy (`MISS`).
- **A4:** Nazwa logiczna (np. `LOCKER-SERVICE`) identyfikuje usługę w kodzie wywołującym, a adres instancji to konkretny host i port uruchomionego procesu. `Heartbeat` okresowo potwierdza w rejestrze, że instancja działa i nie należy jej usuwać.
- **A5:** Mikrousługa otrzyma ścieżkę `/lockers/5`. Kod `404` z bramki (brak trasy) od `404` z usługi (brak zasobu) można odróżnić po logach usługi, nagłówkach diagnostycznych trasy (np. `X-Gateway`) oraz formacie odpowiedzi JSON.
- **A6:** **(a) HTTP:** wynik sprawdzenia dostępności paczkomatu jest potrzebny natychmiast — przy wyłączonej usłudze skrytek wywołanie zakończy się błędem (np. `503` w demonstracji; samo poprawne opisanie niepowodzenia bez podania kodu wystarcza na pełne punkty) i paczka nie powstanie. **(b) RabbitMQ:** historia może zaktualizować się później — przy wyłączonym konsumencie wiadomość zaczeka w kolejce brokera.
- **A7:** Z powodu braku `ACK` broker dostarczy wiadomość ponownie. Aby uniknąć duplikatu, konsument w jednej transakcji bazodanowej sprawdza i zapisuje identyfikator `event_id` przetworzonego zdarzenia, pomijając powtórną zmianę dla znanego `event_id` i wysyłając `ACK`.
- **A8:** Zgodnie z prawem Postela konsument powinien walidować tylko pola wymagane do działania i ignorować nieznane pola dodatkowe. Dzięki temu pojawienie się pola `priority` nie wywołuje błędu deserializacji.
- **A9:** **(a)** Zamiast `localhost` (wskazującego na wnętrze tego samego kontenera) należy użyć nazwy usługi z `compose.yaml` (np. `http://eureka:8761`). **(b)** `ports` publikuje port na maszynie gospodarza, a `expose` dokumentuje port dostępny tylko wewnątrz sieci kontenerowej.
- **A10:** VM uruchamia pełny własny system operacyjny nad hiperwizorem, natomiast kontenery współdzielą jądro systemu gospodarza i są lżejsze. Kolejność od największej do najmniejszej odpowiedzialności zespołu: `IaaS → CaaS → PaaS → SaaS`.

</details>

### Klucz — Grupa B
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy B (B1–B10)</summary>

- **B1:** Bezpośredni dostęp do obcej tabeli omija reguły biznesowe usługi skrytek i silnie sprzęga obie usługi na poziomie schematu bazy. Komunikacja przez API utrzymuje walidację w jednym miejscu i pozwala zmieniać bazę usługi skrytek niezależnie.
- **B2:** Zewnętrzny klient lub inna mikrousługa może wywołać API bezpośrednio z pominięciem formularza. Sama usługa odpowiada za integralność własnych danych i reguł domenowych niezależnie od źródła żądania.
- **B3:** **Słownik w pamięci:** dane tymczasowe, giną po restarcie procesu aplikacji. **SQLite:** trwałe źródło prawdy, dane przetrwają restart aplikacji. **Redis:** osobny proces pamięci podręcznej na kopie odczytów — restart samej aplikacji nie czyści wpisów w Redis (mogą przetrwać do upływu `TTL`), ale nie jest to jedyne źródło prawdy i dane odtwarza się z bazy.
- **B4:** Wyrejestrowanie nieaktywnej instancji w Eurece oraz odświeżenie lokalnego cache rejestru u klienta następuje z opóźnieniem. Usługę wywołującą zabezpiecza się ustawieniem limitu czasu (`timeout`) i kontrolowaną obsługą błędu połączenia.
- **B5:** BFF stosuje się, gdy różne interfejsy (np. web i mobile) potrzebują odmiennych formatów lub agregacji danych z wielu usług. **Zaleta:** API skrojone pod konkretny frontend. **Wada:** konieczność utrzymywania i wdrażania dodatkowych usług pośredniczących.
- **B6:** `Exchange` — przyjmuje wiadomości od producenta i kieruje je dalej; `Routing Key` — etykieta wiadomości używana przy trasowaniu; `Binding` — reguła wiążąca `Exchange` z kolejką; `Queue` — bufor przechowujący wiadomości do odbioru przez konsumenta.
- **B7:** W choreografii usługi reagują bezpośrednio na zdarzenia innych usług, a w orkiestracji centralny orkiestrator wywołuje kolejne kroki i kompensacje. **Zaleta choreografii:** brak centralnego koordynatora przy prostych przepływach. **Zaleta orkiestracji:** łatwiejsza kontrola i obsługa błędów w złożonych procesach.
- **B8:** Monolit rozproszony powstaje, gdy usługi są silnie sprzężone i wymagają wspólnych wdrożeń mimo osobnego uruchamiania. Współdzielona biblioteka modeli domenowych (nadmiarowe DRY) sprawia, że zmiana modelu wymusza jednoczesną przebudowę i wdrożenie wielu usług.
- **B9:** Nasłuch na `127.0.0.1` przyjmuje ruch wyłącznie z wnętrza tego samego kontenera, natomiast `0.0.0.0` otwiera nasłuch na interfejs sieciowy kontenera. Jako `INSTANCE_HOST` usługa musi zgłosić nazwę kontenerową/usługi osiągalną dla innych kontenerów w sieci Compose.
- **B10:** Kontenery usługi działają w obiektach `Pod`, natomiast `Deployment` utrzymuje żądaną liczbę replik, odtwarza uszkodzone Pody i zarządza stopniową aktualizacją (*Rolling Update*). Obiekt `Service` zapewnia stałą nazwę sieciową (DNS) i równoważenie ruchu między replikami.

</details>

### Klucz — Grupa C
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy C (C1–C10)</summary>

- **C1:** Modularny monolit jest lepszy, gdy zespół jest mały, a granice domeny biznesowej nie są jeszcze stabilne. **Argumenty:** brak narzutu sieciowego i prostsze transakcje w jednej bazie; dużo prostsze wdrażanie, testowanie i diagnostyka na starcie.
- **C2:** Stan danych w usłudze musi pozostać całkowicie niezmieniony (ewentualne niezapisane zmiany w transakcji podlegają `rollback`). Usługa nie może potwierdzić sukcesu klientowi ani wywołać efektów ubocznych dla udanej operacji (np. aktualizacji cache lub wysłania zdarzenia).
- **C3:** Wyjątek połączenia lub przekroczenia czasu z Redis należy przechwycić w kodzie usługi (`BYPASS`) i pobrać dane bezpośrednio z bazy SQLite. Dzięki temu usługa nadal zwraca poprawną odpowiedź mimo niedostępności cache.
- **C4:** Nie — żądanie HTTP trafia bezpośrednio z `parcel-service` do instancji `locker-service`. Eureka służy wyłącznie do wcześniejszego pobrania aktualnego adresu IP i portu usługi docelowej.
- **C5:** Umieszczenie reguł biznesowych w bramce rozprasza logikę domenową poza usługę właścicielską i utrudnia niezależne wdrażanie usług. Ponadto wewnętrzne wywołania usługa–usługa omijające bramkę mogłyby wtedy pominąć tę walidację.
- **C6:** Przy jednej wspólnej kolejce odbiorcy dzielą pracę: każde dostarczenie trafia do jednego odbiorcy, a po awarii przed wysłaniem `ACK` tę samą wiadomość może otrzymać drugi. Przy dwóch osobnych kolejkach z pasującym powiązaniem (`Binding`) do `Exchange` reguły routingu kierują zdarzenie do obu kolejek, więc obie usługi dostają własną kopię.
- **C7:** Oznacza to, że tuż po zapisie paczki w pierwszej usłudze jej historia w drugiej usłudze przez chwilę jeszcze nie zawiera nowego wpisu. Spójny stan obu usług zostaje osiągnięty z opóźnieniem, po dostarczeniu i przetworzeniu zdarzenia z kolejki.
- **C8:** Należy zastosować zmianę etapową lub wersjonowanie API (np. `/v2/` albo przejściowe zwracanie obu pól `locker_code` i `box_id` jednocześnie). Stare pole usuwa się dopiero po zaktualizowaniu i wdrożeniu wszystkich usług korzystających z kontraktu.
- **C9:** Uruchomienie kontenera oznacza jedynie start procesu, który może jeszcze inicjalizować bazę lub gniazda sieciowe i nie przyjmować połączeń. W `compose.yaml` definiuje się `healthcheck` na zależności oraz `depends_on` z warunkiem `condition: service_healthy`.
- **C10:** Bramka API staje przed monolitem i pozwala stopniowo przełączać wybrane trasy do nowych mikrousług bez wyłączania systemu. Jest to bezpieczniejsze niż przepisanie od zera, ponieważ ogranicza ryzyko wdrożenia do małych etapów i pozwala na szybkie cofnięcie trasy.

</details>

### Klucz — Grupa D
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy D (D1–D10)</summary>

- **D1:** **Problemy:** zmiana schematu tabeli przez jedną usługę psuje działanie drugiej (silne sprzężenie danych); możliwość pominięcia walidacji i reguł biznesowych właściciela danych oraz blokady zapisu na wspólnym pliku SQLite.
- **D2:** Błąd `422`/`400` oznacza niepoprawny format lub wartość spoza schematu wejściowego (np. nieznany status `xyz`), natomiast `409` oznacza poprawne składniowo dane, które kolidują z aktualnym stanem zasobu (np. próba przejścia skrytki z `free` od razu na `occupied`).
- **D3:** **`HIT`:** klucz istnieje w Redis, więc usługa od razu zwraca dane z pamięci podręcznej bez odpytywania SQLite. **`MISS`:** klucza nie ma w Redis, więc usługa pobiera rekord z SQLite, zapisuje go w Redis z `TTL` i zwraca klientowi.
- **D4:** Układ pozwala rozłożyć ruch HTTP między dwie działające instancje (skalowanie horyzontalne) i utrzymać działanie usługi przy awarii jednej kopii. Nie spełnia jednak wymogu dwóch różnych mikrousług, ponieważ obie instancje uruchamiają tę samą usługę o tej samej odpowiedzialności domenowej, a nie dwie odrębne usługi biznesowe.
- **D5:** Zapis `lb://PARCEL-SERVICE` nakazuje bramce pobrać z Eureki adres aktywnej instancji usługi `PARCEL-SERVICE` i przekazać do niej ruch z równoważeniem obciążenia. Gdy brak aktywnych instancji, bramka zwróci klientowi błąd niedostępności usługi (`503 Service Unavailable`).
- **D6:** Do `Exchange` nie podpięto żadnej kolejki za pomocą pasującego powiązania (`Binding` / `Routing Key`), przez co wiadomość została odrzucona przez wymiennik i nigdzie się nie zapisała.
- **D7:** Jeśli konsument wyśle `basic_ack` przed zapisem do bazy, a chwilę później ulegnie awarii, broker uzna wiadomość za obsłużoną i bezpowrotnie ją usunie. Potwierdzenie `ACK` wysyła się dopiero po trwałym zatwierdzeniu wyniku w bazie (`commit`).
- **D8:** Wysoka spójność (*high cohesion*) oznacza skupienie całej logiki jednego obszaru biznesowego (np. obsługi skrytek) wewnątrz jednej usługi. Luźne sprzężenie (*loose coupling*) oznacza komunikację wyłącznie przez stabilny kontrakt API/zdarzeń, tak aby zmiana wnętrza jednej usługi nie wymuszała zmian w innych.
- **D9:** Katalog z plikiem SQLite należy zamontować na nazwanym wolumenie (`volumes`). Polecenie `docker compose down` usuwa kontenery i sieć, ale **zachowuje** nazwane wolumeny, natomiast `docker compose down -v` usuwa również wolumeny wraz z zapisaną bazą.
- **D10:** W `Monorepo` wszystkie usługi, bramka i `compose.yaml` leżą w jednym repozytorium Git, a w `Multirepo` każda usługa ma osobne repozytorium. **Zaleta `Monorepo`:** łatwe wersjonowanie i wspólne testy integracyjne całego układu. **Wada `Monorepo`:** ryzyko przypadkowego sprzężenia usług i trudniejsze rozdzielenie potoków `CI/CD`.

</details>

### Klucz — Grupa E
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy E (E1–E10)</summary>

- **E1:** Granice wyznacza się wokół spójnych możliwości biznesowych i danych zmienianych razem w ramach jednej reguły domenowej (*bounded context*). Dzięki temu większość operacji i walidacji zamyka się wewnątrz jednej usługi zamiast wymagać łańcucha wywołań HTTP.
- **E2:** Zwracanie `200 OK` ukrywa błędy przed klientami HTTP, bramką API i narzędziami monitorującymi, które uznają żądanie za udane. Z kolei zwracanie `500` dla błędów użytkownika fałszywie sygnalizuje awarię serwera zamiast błędu po stronie wywołującego (`4xx`).
- **E3:** **Wewnątrz usługi:** słownik zostaje zastąpiony zapytaniami i transakcjami SQLAlchemy/SQLite oraz obsługą błędów zapisu, dzięki czemu dane przetrwają restart. **Dla klienta API:** ścieżki endpointów, metody HTTP, kody statusów i struktura JSON pozostają bez zmian.
- **E4:** **Przyczyny:** proces usługi już się zatrzymał, ale klient nadal ma jego adres w swojej kopii rejestru (lub wpis nie został jeszcze usunięty z Eureki); instancja zgłosiła do Eureki nieosiągalny adres hosta lub błędny port (np. `127.0.0.1` wewnątrz kontenera).
- **E5:** **API Gateway:** routing żądań zewnętrznych po ścieżkach i wspólne funkcje przekrojowe (np. uwierzytelnianie, ograniczanie ruchu, nagłówki). **Mikrousługi domenowe:** egzekwowanie reguł biznesowych oraz odczyt i zapis własnych danych w bazie.
- **E6:** **Zaleta RabbitMQ:** odporność na chwilową niedostępność odbiorcy dzięki buforowaniu wiadomości w kolejce i mniejsze sprzężenie czasowe usług. **Wada RabbitMQ:** brak natychmiastowego wyniku operacji (spójność ostateczna) oraz konieczność utrzymania brokera i obsługi duplikatów.
- **E7:** Powstała niespójność (*dual-write*): paczka istnieje w bazie, ale pozostałe usługi nigdy nie dowiedziały się o jej utworzeniu. Wzorzec *Transactional Outbox* zapisuje paczkę i zdarzenie do wysyłki w jednej transakcji bazodanowej, skąd osobny proces bezpiecznie publikuje je do brokera.
- **E8:** **Bezpieczne do współdzielenia:** czysto techniczne narzędzia pomocnicze (np. konfiguracja logowania, obsługa nagłówków korelacji). **Niewskazane do współdzielenia (pułapka DRY):** modele encji bazodanowych i wewnętrzna logika biznesowa poszczególnych usług.
- **E9:** **`Multi-stage build`:** oddziela ciężkie narzędzia budowania (np. JDK i Maven) od docelowego obrazu uruchomieniowego (samo JRE), zmniejszając rozmiar i powierzchnię ataku obrazu. **`.dockerignore`:** wyklucza zbędne pliki lokalne (np. `.venv`, `.git`, bazy testowe) z kontekstu budowania, przyspieszając `docker build`.
- **E10:** Potok `CI/CD` automatyzuje weryfikację i powtarzalne dostarczanie zmian każdej mikrousługi bez ręcznych błędów wdrożeniowych. **Przykładowe kroki:** automatyczne uruchomienie testów jednostkowych i integracyjnych oraz kontrola poprawnego zbudowania obrazu Docker.

</details>

### Klucz — Grupa F
<details markdown="block">
<summary>Rozwiń wzorcowe odpowiedzi dla Grupy F (F1–F10)</summary>

- **F1:** W klasycznym monolicie warstwy i klasy odwołują się do siebie swobodnie, natomiast modularny monolit wymusza wyraźne granice modułów i komunikację przez jawne interfejsy w obrębie jednego procesu. Ułatwia to późniejsze wydzielenie modułu do osobnej usługi bez przepisywania całej logiki.
- **F2:** **`404`:** zasób o wskazanym identyfikatorze nie istnieje w bazie danych usługi. **`409`:** zasób istnieje, lecz jego bieżący stan biznesowy zabrania wykonania żądanej zmiany lub usunięcia (np. próba przejścia skrytki ze stanu `free` od razu na `occupied`).
- **F3:** Baza danych stanowi trwałe źródło prawdy — zapis w samym Redis nie utrwali zmiany w SQLite i grozi jej utratą. Usunięcie klucza w Redis po zatwierdzeniu (`commit`) w bazie sprawia, że kolejny odczyt pobierze już pewną, zatwierdzoną wartość z bazy.
- **F4:** Instancja przekazuje swoją nazwę logiczną, osiągalny adres hosta/IP oraz port (wraz ze statusem zdrowia). Sztywne wpisywanie adresów IP w kodzie uniemożliwia dynamiczne dodawanie nowych instancji i zmianę portów/kontenerów bez modyfikacji i ponownego wdrażania klientów.
- **F5:** Po usunięciu tylko pierwszego segmentu (`/api`) usługa otrzyma żądanie na ścieżkę `/v1/parcels/7` zamiast `/parcels/7`. Ponieważ usługa nie wystawia endpointu z prefiksem `/v1`, zwróci kod `404 Not Found`.
- **F6:** Utworzenie paczki zablokuje **wyłączenie `locker-service`**, ponieważ synchroniczne wywołanie HTTP czeka na wynik sprawdzenia dostępności paczkomatu. Wyłączenie konsumenta historii nie zablokuje utworzenia paczki, o ile działa sam broker RabbitMQ buforujący zdarzenie w kolejce.
- **F7:** Rezerwacja skrytki została już trwale zatwierdzona (`commit`) w osobnej bazie innej mikrousługi, więc lokalna transakcja płatności nie ma do niej dostępu. Zamiast `ROLLBACK` stosuje się **transakcję kompensującą** (jawne wywołanie lub zdarzenie zwalniające zarezerwowaną skrytkę).
- **F8:** Atrapa w teście jednostkowym zwraca sztywno wpisane przez programistę dane, więc test przejdzie nawet wtedy, gdy druga usługa zmieniła rzeczywiste nazwy lub typy pól w JSON. Zgodność realnej komunikacji weryfikują **testy integracyjne** (lub testy kontraktowe).
- **F9:** Przez `ports` wystawia się na hosta bramkę API Gateway (oraz opcjonalnie panele diagnostyczne na czas pracy lokalnej). Mikrousługi domenowe, Redis i broker pozostawia się w sieci wewnętrznej kontenerów, aby klienci zewnętrzni nie mogli ominąć bramki i jej zabezpieczeń.
- **F10:** W `CaaS` zespół sam definiuje obiekty orkiestracji kontenerów (np. `Deployment`, `Service`, sieci), a w `PaaS` dostarcza głównie kod lub obraz, powierzając platformie routing i skalowanie. **Zaleta `CaaS`:** duża kontrola nad architekturą sieciową i wdrożeniową. **Zaleta `PaaS`:** minimalny narzut administracyjny i szybsze wdrożenie.

</details>
