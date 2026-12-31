---
author: Damian Cebulak
pubDatetime: 2026-12-31T09:30:00Z
title: "Batch, pliki i fizyka danych: kiedy nowoczesna architektura potrzebuje kontraktu przepustowości"
slug: batch-pliki-fizyka-danych-eda
featured: false
draft: false
tags: ["software-architecture", "core-banking", "legacy-systems", "event-driven", "system-analysis"]
description: "Czy w dobie Event-Driven Architecture nadal jest miejsce na interfejsy plikowe? O budżecie SLA, ukrytym batchu w zdarzeniach i pliku jako kontrakcie przepustowości."
language: pl
---

Architektura systemu zawsze jest przemyślanym, świadomym doborem najlepszych wzorców do konkretnego problemu i domeny. Nie jest listą odhaczonych trendów ani zbiorem diagramów, które najlepiej wyglądają na slajdzie.

W ostatnich latach łatwo ulec wrażeniu, że dojrzały system musi być w pełni rozproszony (mikroserwisy), zdarzeniowy (Event-Driven) i pozbawiony jakichkolwiek interfejsów plikowych. Tyle że w systemach o dużych wolumenach i twardych oknach rozliczeniowych estetyka podziału na usługi szybko zderza się z fizyką danych. Ten tekst nie jest obroną starego legacy, lecz próbą rozdzielenia mody na rozproszenie od rzetelnego doboru narzędzia do reżimu pracy. To także pokazanie, że poprawne rozproszenie dotyczy nie tylko podziału na usługi, ale również na różne narzędzia i wzorce, tak aby każdy element ekosystemu był dobrany do wykonywanych zadań.

## Event-Driven Architecture: dlaczego ten trend ma sens

Moda na Event-Driven Architecture (EDA) jest w pełni uzasadniona. W wielu kontekstach jest to po prostu najlepszy dostępny wzorzec.

Jej główne zalety to:
* **Luźniejsze sprzężenie** między producentem a konsumentem zmiany stanu.
* **Lepsze skalowanie reakcji** na zdarzenia biznesowe w czasie rzeczywistym lub bliskim rzeczywistemu.
* **Odporność na chwilową niedostępność** części odbiorców dzięki buforowaniu po stronie brokera.
* **Naturalne odwzorowanie procesów i domeny**, w szczególności tam, gdzie kluczowa jest reakcja na fakt.

Problem zaczyna się w momencie, gdy ten sam mechanizm próbujemy potraktować jako uniwersalne rozwiązanie dla każdego przepływu w firmie.

## Czy w takim razie jest jeszcze miejsce na pliki i batch?

Skoro strumienie zdarzeń tak dobrze radzą sobie z integracją, czy nocne przetwarzanie plików w batchu jest już tylko wstydliwym reliktem?

W praktyce granica bywa złudna. Nawet w nowoczesnych systemach zdarzeniowych przy większym ruchu i tak pojawia się **ukryty batch**: brokerzy i konsumenci zbierają wiadomości w mikro-paczki (*micro-batching*), agregują je w oknach czasowych i zapisują do bazy zbiorczo, żeby nie zamęczyć I/O. Skoro fizyka danych i tak wymusza grupowanie pracy, warto robić to świadomie, zamiast ukrywać przetwarzanie wsadowe pod warstwą zdarzeń.

Firmy raczej nie udostępniają informacji o swoich pomyłkach, ale istnieje ciekawy przypadek z 2023 roku w zespole Amazon Prime Video. Nie była to klasyczna wymiana procesu batch na Kafkę, ale zastosowanie architektury rozproszonej do przetwarzania dużej ilości informacji, czyli bardzo podobny problem. Architektura oparta na rozproszonych krokach i orkiestracji przy dużym wolumenie wymagała gigantycznej mocy obliczeniowej. Zespół w ramach optymalizacji zdecydował się finalnie na powrót do bardziej zwartego modelu (coś w stylu monolitu). Pozwoliło to obniżyć koszty infrastruktury o rząd wielkości. Wniosek jest prosty: rozproszenie ma swoją cenę, której trzeba być świadomym.

## Fizyka danych na niskim poziomie: budżet czasu w oknie SLA

W systemach bankowych kluczowym aspektem jest wydajność. Największe banki w Polsce przetwarzają dziesiątki, a nawet setki milionów rachunków oraz miliardy operacji. W takiej skali każda milisekunda i każdy bajt mają duże znaczenie.

Przy dużych wolumenach zasoby zjadają przede wszystkim:
* **Koszt sieciowy na każdym kroku:** przy tysiącach czy milionach żądań czas ucieka na samo nawiązywanie i utrzymywanie połączeń, nagłówki protokołów oraz limity przepustowości.
* **Rozproszony dostęp zamiast pracy na paczkach:** operacje online często uderzają w bazę po kawałku i w pozornie losowej kolejności. Zamiast jednego sprawnego odczytu lub zapisu rośnie liczba osobnych zapytań.
* **Wielokrotne przepakowywanie danych:** po drodze dane potrafią być kilkukrotnie serializowane i mapowane między strukturami (DTO, modele, komunikaty).
* **Kolejki i efekt domina przy zatorach:** gdy część wywołań zwalnia (przez limity, blokady albo bazę), na dłużej zajmuje wątki robocze i pule połączeń. Reszta ruchu online zaczyna stać w kolejce, a ponowienia (retry) potrafią ten korek jeszcze powiększyć.
* **Dodatkowe koszty stałe:** w operacjach online trudniej „rozbić” narzut techniczny (autoryzację, logowanie, transakcję, narzut komunikacyjny) na dużą liczbę rekordów naraz, tak jak robi to dobrze zaprojektowany batch. Tym samym każda operacja online musi podlegać m.in. autoryzacji, podczas gdy w przypadku batcha autoryzujemy cały plik.

Przy dużych wolumenach różnica między trybem online a przetwarzaniem wsadowym sprowadza się do tego, jak często płacimy „podatek techniczny”. W operacjach online każde pojedyncze zdarzenie uruchamia całą machinę od nowa: od narzutu sieciowego i autoryzacji, przez mapowanie struktur danych, aż po osobne zapytanie do bazy i ryzyko blokad czy czekania w kolejce. Dobrze zaprojektowany batch potrafi ten koszt zamortyzować. Zamiast milionów drobnych, losowych operacji pracuje na większych, często posortowanych paczkach danych, co pozwala lepiej wykorzystać lokalność zapisu na dysku, pamięć podręczną i przepustowość łącza. W skrócie: online wygrywa tam, gdzie liczy się natychmiastowa odpowiedź dla pojedynczego użytkownika, ale w momencie, gdy trzeba przepchnąć potężny wolumen danych, wygrywa prostota i ekonomia skali przetwarzania wsadowego.

## Pułapka przyzwyczajeń: nowoczesne podejście do plików

Z drugiej strony architektura nie może opierać się na przyzwyczajeniach. „Zawsze wysyłaliśmy płaski plik na FTP” to nie argument.

Nowoczesny batch wygrywa ekonomią skali tylko wtedy, gdy interfejs plikowy przestaje być luźnym zrzutem z FTP, a staje się **kontraktem danych**. Zamiast nieustrukturyzowanego tekstu i domysłów z dokumentacji dostajemy:
* formaty kolumnowe z kompresją (mniejszy transfer i I/O),
* jawny schemat z wersjonowaniem,
* walidację na wejściu, która zatrzymuje schema drift, zanim zepsuje kolejne etapy,
* sumy kontrolne, metadane i monitoring świeżości.

Kontrakt danych dotyczy przede wszystkim granic integracji (wymiany między systemami czy domenami), a nie każdego pliku roboczego w środku potoku.

## Granice baz danych vs. podejście hybrydowe

Sztywne rozdzielenie baz danych świetnie porządkuje odpowiedzialność zespołów w ruchu transakcyjnym, ale w procesach przekrojowych (księgowanie, raportowanie, rekonsyliacja) potrafi podbić koszt i utrudnić spójny audyt. W realnych systemach często wygrywa więc podejście hybrydowe.

Warto jednak uważać na samo słowo „hybryda”, bo w dyskusjach architektonicznych bywa ono mocno nadużywane i łatwo rozmyć granicę między tym, co nią jest, a co nie.

* **Czym hybryda nie jest:** nie jest wymówką dla współdzielonej bazy danych bez kontraktów, w której różne usługi po cichu czytają i modyfikują te same tabele.
* **Czym jest:** jest świadomym rozdzieleniem warstwy bieżącej reakcji (projekcje odczytowe, strumienie) od jednoznacznego źródła prawdy dla księgowania i uzgadniania.

To temat na tyle szeroki i ważny, że w przyszłości poświęcę mu osobny, dedykowany wpis na blogu.

W praktyce oznacza to prostą regułę: strumienie i projekcje przyspieszają reakcję oraz poprawiają doświadczenie operacyjne, podczas gdy księga i procesy uzgadniające bronią spójności oraz odpowiedzialności.

## Praktyczny kompas: matryca decyzji

| Kryterium | API (synchroniczne) | Event-Driven | Plik / batch |
| :--- | :--- | :--- | :--- |
| **Główna siła** | Bezpośrednia odpowiedź i prosty kontekst pojedynczej operacji | Reakcja na zmiany stanu i luźne sprzężenie | Przepustowość, punkt odcięcia i audytowalność |
| **Typowy reżim** | Niska latencja, ruch interaktywny | Przepływy asynchroniczne, bieżące powiadomienia | Duże wolumeny, okna rozliczeniowe, backfill |
| **Koszt błędów** | Błędy kaskadowe, timeouty, blokady | DLQ, duplikaty, trudna rekonstrukcja kolejności | Koszt opóźnienia okna SLA i korekty paczki |
| **Kiedy unikać** | Masowego przenoszenia milionów rekordów | Gdy wymagany jest twardy cut-off i pełna rekonsyliacja | Gdy wymagane są szybkie odpowiedzi i elastyczna integracja z innymi systemami lub modułami |

Powyższe trzy perspektywy to nie wszystko. Każda z nich powinna komunikować się z rdzeniem (*single source of truth*), gdzie księgowane są operacje.

![Trzy warstwy architektury: API synchroniczne, Event-Driven oraz Plik/Batch komunikujące się ze wspólnym rdzeniem Single Source of Truth](/assets/022-warstwy-architektury-core-banking.jpg)

## Podsumowanie

Dojrzała architektura nie polega ani na bezrefleksyjnym wyrzucaniu plików w imię mody na rozproszenie, ani na trzymaniu się ich z przyzwyczajenia. Chodzi o dopasowanie kontraktu do fizyki danych i domeny, tak aby tam, gdzie liczy się wolumen i zamknięcie okresu, technologia pomagała utrzymać porządek, zamiast go utrudniać.
