# Pula pytań na kolokwium praktyczne — Projektowanie aplikacji webowych opartych o mikrousługi

**Zakres:** LAB1–LAB6  
**Zasady kolokwium:**
- Kolokwium składa się z **10 pytań** wybranych z poniższej puli zagadnień.
- Czas trwania wynosi **25–30 minut**.
- Na każde pytanie należy odpowiedzieć zwięźle — w **1–2 zdaniach** albo w formie **krótkiej listy punktowej** (np. wskazując zalety/wady lub konkretne elementy). Odpowiedzi można odnosić do własnego projektu laboratoryjnego lub do przykładowego systemu paczkomatów.
- Za każde pytanie można uzyskać **0–2 pkt** (łącznie **20 pkt**, próg zaliczenia: **10 pkt — 50%**).

---

## 1. Wyznaczanie granic odpowiedzialności i projektowanie API (LAB1)

1. Co różni klasyczny monolit o silnie splątanym kodzie od **modularnego monolitu** i dlaczego modularny monolit ułatwia ewentualne późniejsze wydzielenie mikrousługi?
2. Czym uruchomieniowo różni się mikrousługa od modułu w modularnym monolicie? Należy wymienić w punktach po 2 zalety i 2 wady wydzielenia modułu do osobnej mikrousługi.
3. W jakiej sytuacji dla nowego projektu webowego lepszym wyborem na start będzie **modularny monolit** niż od razu podział na kilka mikrousług? Należy podać w punktach 2 argumenty praktyczne.
4. Na jakiej podstawie należy wyznaczać granice odpowiedzialności między dwiema mikrousługami (np. `locker-service` i `parcel-service`), aby ograniczyć liczbę synchronicznych wywołań sieciowych między nimi?
5. Dlaczego w poprawnie zaprojektowanym systemie usługa paczek komunikuje się z usługą skrytek przez jej API, zamiast odczytywać lub modyfikować bezpośrednio jej tabele w bazie danych?
6. Dwie mikrousługi korzystają ze wspólnej bazy SQLite i nawzajem modyfikują swoje tabele. Należy wymienić w punktach 2 problemy praktyczne, które wywoła takie rozwiązanie podczas rozwoju i wdrażania systemu.
7. Dlaczego regułę biznesową (np. zakaz przejścia skrytki ze stanu `free` od razu na `occupied`) trzeba weryfikować w kodzie mikrousługi, nawet jeśli sprawdza ją już formularz w interfejsie użytkownika?
8. Czym w API REST różni się błąd walidacji danych wejściowych (`422` / `400`) od błędu naruszenia reguły biznesowej (`409`)? Należy podać po 1 przykładzie obu sytuacji dla tego samego endpointu.
9. Należy podać w trzech krótkich punktach po jednym przykładzie sytuacji w API usługi, w której należy zwrócić kod `422`, `404` oraz `409`.
10. W jakim przypadku operacja `PATCH` lub `DELETE` w API mikrousługi powinna zwrócić kod `404`, a w jakim `409`? Należy wskazać różnicę w dwóch krótkich punktach.
11. Klient wysłał do API żądanie zmiany statusu zasobu, które naruszyło regułę biznesową (`409`). Co musi wydarzyć się ze stanem danych w usłudze oraz jakie efekty uboczne nie mogą wtedy wystąpić?
12. Dlaczego zwracanie kodu `200 OK` z komunikatem błędu w JSON albo kodu `500` dla niepoprawnych danych klienta utrudnia integrację usług i monitoring w API Gateway?

---

## 2. Zapisywanie danych w bazie i obsługa pamięci podręcznej (SQLite, Redis) (LAB2)

13. Podczas przenoszenia danych usługi ze słownika w pamięci do bazy SQLite (LAB1 → LAB2) należy wskazać w dwóch punktach: co zmienia się wewnątrz usługi, a co musi pozostać niezmienione dla klienta API.
14. Należy wskazać w trzech krótkich punktach rolę oraz zachowanie po restarcie samej aplikacji dla: słownika w pamięci procesu, bazy danych (SQLite) i pamięci podręcznej (Redis).
15. Należy opisać w dwóch krótkich punktach różnicę przebiegu odczytu `GET /lockers/1` we wzorcu `cache-aside` podczas trafienia (`HIT`) oraz braku wpisu (`MISS`) w Redis.
16. Dlaczego podczas aktualizacji zasobu (`PATCH`) należy najpierw zatwierdzić zmianę w bazie SQLite, a dopiero potem usunąć wpis w Redis (zamiast aktualizować wyłącznie sam Redis)?
17. W usłudze ze wzorcem `cache-aside` aktualizacja rekordu w bazie powiodła się, ale usunięcie starego wpisu w Redis zwróciło błąd. Jaki skutek zauważy klient przy kolejnym odczycie `GET` i jaką rolę pełni wtedy `TTL`?
18. Jak należy zaimplementować obsługę endpointu odczytu `GET` w mikrousłudze, aby awaria serwera Redis nie blokowała działania systemu?

---

## 3. Rejestracja i odnajdywanie usług w rejestrze (Eureka) (LAB3)

19. Jakie 3 podstawowe informacje instancja mikrousługi przekazuje do serwera Eureka przy starcie i dlaczego wpisywanie adresów IP usług na stałe w kodzie utrudnia skalowanie?
20. Czym w rejestrze Eureka różni się nazwa logiczna usługi od adresu instancji oraz do czego służy wysyłany cyklicznie sygnał `heartbeat`?
21. Czy wywołanie biznesowe `GET /lockers/10` z `parcel-service` do `locker-service` przechodzi fizycznie przez serwer Eureka? Należy wyjaśnić w 1–2 zdaniach właściwą rolę Eureki w tym wywołaniu.
22. Uruchomiono dwie kopie `locker-service` na różnych portach i zarejestrowano je w Eurece pod tą samą nazwą logiczną `LOCKER-SERVICE`. Co daje taki układ w systemie i dlaczego nie spełnia on wymogu projektowego posiadania dwóch różnych mikrousług?
23. Dlaczego bezpośrednio po wyłączeniu jednej z instancji usługi żądania HTTP mogą nadal do niej trafiać i jak zabezpieczyć usługę wywołującą przed zawieszeniem?
24. Instancja usługi widnieje w panelu Eureki ze statusem `UP`, ale wywołanie HTTP z innej usługi kończy się błędem połączenia. Należy wymienić w punktach 2 możliwe przyczyny techniczne takiej sytuacji.

---

## 4. Kierowanie ruchem klientów i diagnostyka tras (API Gateway) (LAB4)

25. Należy wymienić w punktach 2 zadania należące do odpowiedzialności bramki API Gateway oraz 2 zadania, które muszą pozostać w mikrousługach domenowych.
26. Klient wysyła `GET /api/lockers/5` do bramki skonfigurowanej z trasą `/api/lockers/**`, filtrem `StripPrefix=1` i celem `lb://LOCKER-SERVICE`. Jaką ścieżkę otrzyma mikrousługa i jak odróżnić kod `404` zwrócony przez samą bramkę od `404` z mikrousługi?
27. W bramce skonfigurowano trasę `Path=/api/v1/parcels/**`, ale omyłkowo ustawiono `StripPrefix=1` zamiast `StripPrefix=2` dla usługi wystawiającej endpoint `/parcels`. Jaką ścieżkę otrzyma usługa dla żądania `GET /api/v1/parcels/7` i jakim kodem HTTP się to zakończy?
28. Co oznacza zapis `uri: lb://PARCEL-SERVICE` w konfiguracji trasy Spring Cloud Gateway i jaki kod błędu otrzyma klient zewnętrzny, gdy w Eurece nie ma żadnej działającej instancji tej usługi?
29. Dlaczego reguły walidacji domenowej (np. sprawdzanie, czy dana skrytka może zmienić stan) nie powinny być przenoszone z mikrousług do konfiguracji lub kodu bramki API Gateway?
30. Kiedy zamiast jednej wspólnej bramki API Gateway warto zastosować wzorzec BFF (*Backend for Frontend*)? Należy podać 1 zdanie wyjaśnienia oraz po 1 zalecie i 1 wadzie BFF.

---

## 5. Komunikacja asynchroniczna, spójność ostateczna i wzorzec Saga (RabbitMQ) (LAB5)

31. Należy wymienić w punktach po 1 głównej zalecie i 1 głównej wadzie zastąpienia bezpośredniego wywołania HTTP komunikacją asynchroniczną przez broker RabbitMQ.
32. W systemie należy: (a) sprawdzić przed utworzeniem przesyłki, czy docelowy paczkomat jest dostępny, (b) dopisać zdarzenie do historii przesyłki. Należy wskazać w dwóch punktach, który mechanizm (HTTP czy RabbitMQ) wybrać do każdego zadania i jak zachowa się operacja przy wyłączonym odbiorcy.
33. Usługa `parcel-service` wywołuje synchronicznie `locker-service` przez HTTP, a po zapisie paczki publikuje zdarzenie do RabbitMQ. Która awaria zablokuje utworzenie paczki: wyłączenie konsumenta historii czy wyłączenie `locker-service`? Należy uzasadnić w 1–2 zdaniach.
34. Należy wskazać w czterech krótkich punktach rolę elementów w RabbitMQ na drodze wiadomości od producenta do konsumenta: `Exchange`, `Routing Key`, `Binding` oraz `Queue`.
35. Czym różni się podłączenie dwóch instancji tej samej usługi do **jednej wspólnej kolejki** RabbitMQ od podłączenia dwóch różnych usług do **dwóch osobnych kolejek** powiązanych z tym samym `Exchange`, gdy obie kolejki mają powiązanie pasujące do tego zdarzenia?
36. Producent opublikował wiadomość do `Exchange` z kluczem `parcel.created`, nie otrzymując błędu, ale żaden konsument jej nie odebrał i w kolejkach widnieje `0` wiadomości. Jaka jest najbardziej prawdopodobna przyczyna w konfiguracji AMQP?
37. Na czym polega spójność ostateczna (*eventual consistency*) w momencie publikacji zdarzenia `parcel.created` z usługi paczek do usługi historii przez RabbitMQ?
38. Dlaczego konsument RabbitMQ nie powinien wysyłać potwierdzenia `basic_ack` na samym początku odbioru wiadomości (przed zapisaniem wyniku operacji do własnej bazy danych)?
39. Konsument RabbitMQ zapisał zmianę w bazie, lecz uległ awarii przed wysłaniem potwierdzenia `ACK`. Co zrobi broker i jak za pomocą identyfikatora `event_id` zapobiec podwójnemu skutkowi operacji?
40. Usługa zatwierdziła nową paczkę w bazie (`commit`), ale uległa awarii ułamek sekundy przed wysłaniem zdarzenia do RabbitMQ. Jaki problem spójności powstał i jak w 1 zdaniu rozwiązuje go wzorzec *Transactional Outbox*?
41. Czym różni się choreografia od orkiestracji podczas realizacji wieloetapowego procesu rozproszonego (wzorzec Saga)? Należy podać 1 zdanie różnicy oraz po 1 zalecie obu podejść.
42. We wzorcu Saga płatność w kolejnym kroku procesu zakończyła się odmową po wcześniejszym zarezerwowaniu skrytki w innej usłudze. Dlaczego nie można cofnąć rezerwacji zwykłym `ROLLBACK` bazy danych i jaki mechanizm stosuje się w zamian?

---

## 6. Ewolucja kontraktu, spójność, sprzężenie i zasada DRY (LAB5–LAB6)

43. Co oznaczają pojęcia wysokiej spójności wewnętrznej (*high cohesion*) i luźnego sprzężenia (*loose coupling*) na przykładzie podziału systemu na mikrousługi?
44. Kiedy system mikrousług staje się antywzorcem „monolitu rozproszonego” (*distributed monolith*) i dlaczego współdzielenie jednej biblioteki modeli domenowych między usługami (pułapka DRY) temu sprzyja?
45. Należy wskazać w dwóch punktach: jaki rodzaj kodu można bezpiecznie współdzielić między mikrousługami, a jakiego kodu nie należy umieszczać we wspólnej bibliotece ze względu na pułapkę DRY.
46. Producent zaczął dołączać nowe pole `priority` do publikowanego komunikatu JSON, zanim zaktualizowano konsumenta. Jak należy skonfigurować odczyt danych u konsumenta zgodnie z prawem Postela, aby usługa nie odrzucała nowych wiadomości?
47. W usłudze trzeba zmienić nazwę wymaganego pola w odpowiedzi JSON (np. z `locker_code` na `box_id`), z którego korzysta już inna usługa. Jak przeprowadzić taką zmianę kontraktu bez zatrzymywania całego systemu?
48. Dlaczego testy jednostkowe z atrapami (*mocks*) nie wykryją niezgodności kontraktu JSON między dwiema niezależnie rozwijanymi usługami i jaki rodzaj testu pozwala to zweryfikować?

---

## 7. Konteneryzacja, orkiestracja i rozwój architektury (Docker Compose, Kubernetes, CI/CD) (LAB6)

49. Jaką korzyść daje budowanie wieloetapowe (*multi-stage build*) w `Dockerfile` (np. osobny etap Mavena i osobny obraz JRE dla bramki API Gateway) oraz jaką rolę pełni plik `.dockerignore`?
50. Dlaczego aplikacja Python/FastAPI wewnątrz kontenera musi nasłuchiwać na `0.0.0.0` zamiast `127.0.0.1` oraz jaki adres hosta (`INSTANCE_HOST`) musi zgłaszać do Eureki w sieci Docker Compose?
51. Należy odpowiedzieć po 1 zdaniu w dwóch punktach: (a) czym zastąpić adres `localhost` w połączeniach między kontenerami i dlaczego, (b) czym różni się dyrektywa `ports` od `expose` w `compose.yaml`.
52. Które komponenty projektu mikrousługowego należy w `compose.yaml` wystawić na hosta przez `ports`, a które pozostawić wyłącznie w sieci wewnętrznej kontenerów i dlaczego?
53. Jak w `compose.yaml` zachować plik bazy SQLite poza cyklem życia pojedynczego kontenera oraz czym różni się skutek polecenia `docker compose down` od `docker compose down -v`?
54. Czym różni się samo uruchomienie kontenera bazy lub brokera od jego gotowości do pracy i jak w `compose.yaml` wstrzymać start mikrousługi do czasu pełnej gotowości zależności?
55. Należy wskazać w 1 zdaniu główną różnicę między maszyną wirtualną (VM) a kontenerem oraz uporządkować modele `IaaS`, `CaaS`, `PaaS` i `SaaS` od największej do najmniejszej odpowiedzialności administracyjnej zespołu.
56. Czym z perspektywy zespołu programistycznego różni się wdrożenie mikrousług na klastrze `CaaS` (np. Kubernetes) od wdrożenia w modelu `PaaS`? Należy wskazać po 1 zalecie każdego z tych dwóch modeli.
57. Jakie obiekty w Kubernetes odpowiadają definicji uruchamianej usługi aplikacyjnej oraz jej stałej nazwie sieciowej z `Docker Compose`? Należy krótko wskazać ich rolę.
58. Należy wyjaśnić w 1 zdaniu, jak API Gateway pomaga wydzielić mikrousługę z monolitu wzorcem *Strangler Fig*, oraz wskazać, dlaczego takie podejście jest bezpieczniejsze niż przepisanie systemu od zera.
59. Czym różni się organizacja kodu w modelu `Monorepo` od `Multirepo` oraz jaka jest po 1 zalecie i 1 wadzie `Monorepo` w projekcie złożonym z kilku mikrousług?
60. Jaką rolę pełni automatyczny potok `CI/CD` w architekturze mikrousługowej? Należy wymienić 2 kroki weryfikacyjne, które powinny wykonać się automatycznie przed wdrożeniem obrazu kontenera.
