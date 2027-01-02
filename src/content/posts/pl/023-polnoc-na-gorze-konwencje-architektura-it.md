---
author: Damian Cebulak
pubDatetime: 2027-01-04T09:30:00Z
title: "Północ na górze: jak jedna decyzja utrwala nasze modele myślenia"
slug: polnoc-na-gorze-konwencje-architektura-it
featured: false
draft: false
tags: ["refleksja", "software-architecture", "business-analysis"]
description: "Od orientacji map i reguły prawej dłoni po architekturę IT i analizę biznesową. Refleksja nad tym, jak arbitralne decyzje zamieniają się w niewidoczne dogmaty."
language: pl
---

Ostatnio, oglądając model Układu Słonecznego, przyszła mi do głowy refleksja nad tym, jak jedna decyzja może zmienić i ugruntować perspektywę na kolejne pokolenia oraz kolejne modele myślenia.

W kosmosie nie da się obiektywnie stwierdzić, gdzie jest „góra”, a gdzie „dół”. Przestrzeń kosmiczna nie ma własnego układu odniesienia ani pionu – to my, ludzie, narzucamy jej orientację, żeby łatwiej było ją sobie wyobrazić i opisać.

Dobrze widać to w łańcuchu konwencji, który utrwalił nasz sposób patrzenia na świat:

* **Określenie północy.** Samo określenie północy jest niezwykłe, gdyż nasza cywilizacja, rozwijając się na północnej półkuli, dysponowała jasnym punktem odniesienia w pobliżu bieguna (Gwiazdą Polarną). Na półkuli południowej brakuje tak wygodnej, pojedynczej gwiazdy tuż przy biegunie. Ponadto ziemski biegun magnetyczny jest zbliżony do osi obrotu, więc kompas dodatkowo utrwalił ten kierunek.

* **Północ na górze mapy.** Historycznie i kulturowo przyjęliśmy orientację, w której „północ” znajduje się u góry arkusza.

* **Paradoks bieguna magnetycznego Ziemi.** Biegun magnesu wskazującego północ nazwano północnym biegunem. Po latach, wraz ze zrozumieniem istnienia biegunów magnetycznych, okazało się, że przyjęta konwencja sprawia, iż na północy znajduje się magnetyczny biegun południowy – bo tylko biegun południowy przyciąga biegun północny.

* **Reguła prawej dłoni zamiast lewej.** W fizyce i astronomii to umowna konwencja matematyczno-fizyczna. Powiązana jest ona z orientacją układu współrzędnych i kierunkiem obrotu na Ziemi – czyli północą na górze. Konwencję tę stosuje się przy porządkowaniu biegunów i kierunków wirowania także poza Ziemią.

* **Prezentacja Układu Słonecznego.** Standardowe schematy Układu Słonecznego „z lotu ptaka” pokazują go od strony północnego bieguna ekliptyki (gdzie obieg planet jest dla nas intuicyjnie uporządkowany, w tym przypadku przeciwnie do ruchu wskazówek zegara). To wygodna konwencja opisu i wizualizacji, a nie fizyczne „wymuszenie” ze strony samej natury – Układ Słoneczny nie ma określonej „góry”.

Tym samym decyzja o kierunkach na mapie podjęta wieki temu przełożyła się na sposób prezentacji układów planetarnych oraz spowodowała małą niekonsekwencję polegającą na tym, że magnetyczny biegun północny znajduje się na południu.

## Jak to przekłada się na architekturę IT i analizę biznesową?

Dokładnie ten sam mechanizm działa w naszych projektach. Gdy raz przyjmiemy pewien model danych, podział na moduły albo sposób nazewnictwa, kolejne pokolenia zespołów traktują go nie jako jedną z możliwych umów, ale jako „obiektywną prawdę” o domenie.

* **W architekturze IT:** Uproszczenie takie jak pseudomodułowość – na przykład podział systemu na katalogi bez twardych interfejsów albo skrót w modelu danych przyjęty „na chwilę” przy pierwszym MVP – bywa pragmatycznym kompromisem na wczesnym etapie, dopóki nie udaje docelowej struktury. Jej jedynym zadaniem jest ustawienie granic dla dziedzin, ale bez dyscypliny te granice szybko się zacierają i stają się domyślnym punktem odniesienia dla kolejnych integracji, pogłębiając **dług poznawczy**.

* **W analizie biznesowej:** W złożonych systemach bez aktualnej dokumentacji pojawia się **dług intencji** – gubimy zapis o tym, *dlaczego* podjęto konkretną decyzję i jakie alternatywy odrzucono. W efekcie analitycy, deweloperzy, a dziś także narzędzia AI, zaczynają traktować historyczne obejścia i przypadkowe decyzje jako nienaruszalne reguły biznesowe – dlatego ani opis, ani sama AI nie zastąpią weryfikacji kontekstu i dowodów w kodzie.

## Podsumowanie

Wniosek z tej refleksji jest szerszy niż sama astronomia czy informatyka: wielu rzeczy, które bierzemy za twardą rzeczywistość, nie wymusza sama natura ani logika biznesowa, tylko ciągłość przyjętych umów. Gdy raz ustalimy kierunek patrzenia, kolejne modele, wykresy, architektury i intuicje bardzo chętnie się do niego dopasowują – aż do momentu, gdy rozjazd między etykietą a rzeczywistością (jak w przypadku biegunów magnetycznych) stanie się zbyt kosztowny, by go ignorować.

Dlatego w projektach tak ważne jest zapisywanie nie tylko tego, *jak* coś działa, ale też *dlaczego* akurat taką „północ” wybraliśmy – i regularne sprawdzanie, czy dawna konwencja nadal nam służy.
