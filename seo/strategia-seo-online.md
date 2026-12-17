> Strategia SEO dla professionalenglish.com.pl, wersja tekstowa do przeglądu. Wersja interaktywna: plik `seo/strategia-seo-online.html` w repozytorium kchryn/github-demo.

professionalenglish.com.pl · strategia SEO

# Jak zdobyć widoczność na frazy „online”

Google już pokazuje stronę na ponad 12 tys. wyświetleń zapytań z „online” w kwartale, ale prawie zawsze na drugiej stronie wyników. Strategia skupia się na tym, żeby przenieść te frazy z pozycji 11–20 do pierwszej piątki, zaczynając od Business English i angielskiego dla firm.

Dane: Google Search Console, 5.07–4.10.2026 (3 mies.) Przygotowano: 7.10.2026 Aktualizacja: 17.12.2026 (audyt Pozycjonusz + crawl strony)

Wersja z 7.10 powstała bez dostępu do strony (tylko GSC i indeks Google). W aktualizacji z 17.12 stronę przeskanowano bezpośrednio (30.11, ponownie 17.12) i porównano z audytem Pozycjonusz. Wnioski i zmiany priorytetów są w sekcji „Aktualizacja” poniżej, a sekcje 3, 4, 7, 8 i 9 zostały do nich dopasowane. Sprawdzono też przygotowaną nową wersję strony na pesastro.englishtests.pl (crawl 91 adresów, 17.12).

Aktualizacja · 17.12.2026

## Co się zmieniło od października i co wnosi audyt Pozycjonusz

**Najważniejsze:** nowa wersja strony (pesastro.englishtests.pl) wdraża większość architektury z tej strategii: hub online, osobne strony angielskiego online dla dorosłych, dzieci i lekcji 1:1, przebudowane Business English i „dla firm”, FAQ na stronach ofertowych oraz przekierowania wszystkich adresów z ruchem w GSC. Przed publikacją trzeba jednak poprawić kilka błędów (niżej), bo inaczej strona straci dane strukturalne, pomiar ruchu i część adresów.

Audyt Pozycjonusz (wynik 62/100, raport ważny do 30.12.2026) potwierdza główny kierunek strategii: osobne strony pod intencje, FAQ, treści wspierające i widoczność w AI. Zmienia jeden priorytet: **budowa linków musi ruszyć wcześniej**. Crawl strony pokazał też kilka problemów, których nie widać było w GSC ani w audycie.

### Stan wdrożenia: obecna strona i nowa wersja

Obecna strona: crawl 30.11, ponownie 17.12. Nowa wersja: pesastro.englishtests.pl, crawl 17.12.

| Zadanie ze strategii                                                                                                                  | Obecna strona | Nowa wersja | Komentarz                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------|---------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Przekierowania starych i zdublowanych adresów (lektorzy, szablony, TOEFL, „komunikatyna”, dzieci-new, galerie, przewodnik półkolonii) | zrobione      | zrobione    | W nowej wersji wszystkie 68 adresów z wyświetleniami w GSC zwraca 200 lub 301                                                                                                                                             |
| 301 z /kursy-jezykowe-dla-firm-2/ na stronę dla firm                                                                                  | otwarte       | zrobione    |                                                                                                                                                                                                                           |
| /ankieta-dla-bsh/ poza indeksem                                                                                                       | zrobione      | zrobione    | Produkcja: noindex; nowa wersja: 301 na stronę dla firm                                                                                                                                                                   |
| Hub /kursy-jezykowe-online-z-lektorem/: H1, opis, FAQ, ceny                                                                           | otwarte       | zrobione    | Produkcja: brak H1 i opisu. Nowa wersja: „Szkoła językowa online – kursy językowe z lektorem 1:1”, FAQ, od 110 zł, „dowolne miasto”                                                                                       |
| Strony pod intencje online                                                                                                            | otwarte       | zrobione    | Nowe: /angielski-online/, /angielski-online-dla-doroslych/, /angielski-online-dla-dzieci/, /angielski-online-lekcje-indywidualne/, /kurs-fce-ielts-online/, /kurs-stanag-online/, /zajecia-jezykowe-online-jak-wygladaja/ |
| Business English: tytuł, opis, treść, FAQ                                                                                             | otwarte       | zrobione    | „Angielski biznesowy - kurs Business English online i w Rzeszowie”, sekcja „Kurs online z dowolnego miasta”, ceny, FAQ                                                                                                    |
| Strona dla firm pod HR i online                                                                                                       | otwarte       | zrobione    | Audyt językowy, raporty frekwencji, grupy firmowe, 1:1 i online, FAQ. Brak ceny „od”                                                                                                                                      |
| Technical English                                                                                                                     | otwarte       | zrobione    | Rzeszów i online, ceny, FAQ, Aviation English                                                                                                                                                                             |
| Tytuł bloga                                                                                                                           | otwarte       | zrobione    | „Blog szkoły językowej”                                                                                                                                                                                                   |
| Cennik z cenami online                                                                                                                | zrobione      | zrobione    | H1 nadal tylko „Cennik”                                                                                                                                                                                                   |
| Tytuł strony głównej z „online”                                                                                                       | otwarte       | otwarte     | W obu wersjach „Szkoła językowa Rzeszów \| kurs języka angielskiego”                                                                                                                                                      |
| /kursy-wakacyjne-online/: opis, FAQ                                                                                                   | otwarte       | otwarte     | Brak meta description w obu wersjach; poprawić przed kwietniem                                                                                                                                                            |
| /egzamin-toefl/                                                                                                                       | otwarte       | otwarte     | Bez zmian; 4 obrazy bez alt                                                                                                                                                                                               |
| Schema Course z courseMode: online                                                                                                    | częściowo     | otwarte     | Nowa wersja ma tylko FAQPage i BreadcrumbList; patrz lista błędów niżej                                                                                                                                                   |
| Cienkie strony                                                                                                                        | otwarte       | częściowo   | /kursy-jezykowe-z-dofinansowaniem-ue/ (96 słów, 16 kliknięć w GSC), /audyt-jezykowy/ (118), /kursy-jezykowe-dla-mlodziezy/ (180), część profili lektorów (~115)                                                           |

### Audyt Pozycjonusz a strategia

| Ustalenie audytu                                                                                                                                    | Ocena             | Co z tym robimy                                                                                                                                                                      |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Widoczność SEO 22/100; „angielski online” (~3 600/mc), „kurs angielskiego”, „szkoła językowa”, „angielski dla dzieci”, „kursy językowe” poza TOP 20 | zgodne            | GSC potwierdza („angielski online” poz. 63). Zostaje kolejność: najpierw długi ogon z GSC, potem „angielski online” jako fraza główna huba                                           |
| Profil linków: DR 22 vs mediana 36, 671 domen linkujących vs 973, lider fluentbe.com (DR 44)                                                        | zmienia priorytet | Link building przesunięty na miesiąc 1–2 (sekcje 7 i 8). Liczy się jakość: najmocniejsze obecne „linki” to blogspot, appspot, yandex, similarweb, a liczba domen spada o 23 w 30 dni |
| Konkurenci: fluentbe.com, elingwista.com, talkersi.pl; AI poleca Berlitz, British Council, eTutor                                                   | uzupełnia         | Dodane do sekcji 7: analiza ich linków i stron online                                                                                                                                |
| Widoczność w AI 35/100, brak cytowań w AI Overviews; llms.txt i dostęp botów AI w porządku                                                          | zgodne            | Sekcja 6 (FAQ, odpowiedzi wprost) bez zmian                                                                                                                                          |
| Profil Firmy: 5★, 127 opinii, kompletność 100%; brak postów od 27.05, mało atrybutów                                                                | zgodne            | Posty 1–2 razy w miesiącu, w tym o ofercie online; dodać atrybuty                                                                                                                    |
| Brak tagu Google Ads i pomiaru konwersji                                                                                                            | zgodne            | Pomiar konwersji (formularz, telefon, e-mail) w GA4/GTM jako warunek wstępny, przed kampaniami                                                                                       |
| Brak HSTS, 5 blokujących skryptów, link http:// do store.professionalenglish.com.pl, brak linku „O nas”                                             | zgodne            | Drobne poprawki techniczne; dodać „O nas” (np. /nasz-zespol-professional-english-school/) w menu                                                                                     |
| „2 URL-e w sitemap, ~10 stron w Google”                                                                                                             | błąd raportu      | Mapa ma 85 stron i 26 wpisów; GSC pokazuje ponad 100 stron. Raport policzył podmapy jako adresy                                                                                      |
| „Zduplikowane meta tagi” na każdej stronie                                                                                                          | przesadzone       | To podwójny tag `generator`; bez wpływu na SEO                                                                                                                                       |
| „Mało tekstu względem kodu” (1 500–4 000 zł na poprawę)                                                                                             | przesadzone       | Nie jest czynnikiem rankingowym; nie warto na to wydawać                                                                                                                             |
| Próbka 11 adresów, w tym 6 profili lektorów                                                                                                         | luka raportu      | Raport nie sprawdził stron z ofertą online, więc pominął brak H1 i opisu na hubie                                                                                                    |

### Nowe zadania, których nie było w wersji z października

- **Nazwa w Profilu Firmy** brzmi „Szkoła Językowa - Professional English School \| Nauka Języka Angielskiego \| Kursy Językowe Dla Firm \| Półkolonie”. Dopisywanie fraz do nazwy łamie zasady Google i grozi zawieszeniem profilu z 127 opiniami. Zmienić na prawdziwą nazwę firmy.
- **Post w Profilu Firmy z 27.05.2026** zaczyna się od „Mam wszystkie potrzebne informacje. Oto gotowy tekst oferty do Google Moja Firma:”. Ktoś wkleił całą odpowiedź asystenta AI. Poprawić lub usunąć.
- **TOEFL**: /egzamin-toefl/ opisuje centrum egzaminacyjne ETS, a nie kurs. Tytuł „Kurs TOEFL online” z sekcji 4 stosować tylko, jeśli szkoła prowadzi przygotowanie do egzaminu online. Jeśli nie, zostawić tytuł o centrum egzaminacyjnym, np. „Egzamin TOEFL iBT w Rzeszowie – centrum ETS”.
- **Hub online na obecnej stronie** (w nowej wersji już poprawiony): dodać H1 („Szkoła językowa online – angielski z lektorem na żywo”) i meta description; to pierwsze zadanie z listy.

### Błędy w nowej wersji do poprawy przed wdrożeniem

| Problem w pesastro.englishtests.pl                                                                                                     | Ryzyko  | Działanie                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------|
| Brak Google Analytics / Tag Managera na wszystkich stronach                                                                            | wysokie | Bez tego po wdrożeniu nie da się zmierzyć efektów. Wgrać GA4/GTM i od razu pomiar konwersji (formularz, telefon, e-mail)       |
| Strona główna ma tylko schema FAQPage; zniknęły LocalBusiness, AggregateRating, Organization, WebSite, BreadcrumbList z obecnej wersji | wysokie | Przywrócić dane strukturalne (wtyczka SEO lub JSON-LD), dodać Course z `courseMode: online` na stronach kursów                 |
| Testy językowe (/test-j-angielski-online/ i inne) przekierowują 302 na inną domenę (pes.englishtests.pl); mapa witryny też             | wysokie | Po wdrożeniu testy i mapa witryny muszą działać pod professionalenglish.com.pl, bez przekierowań na adresy testowe             |
| Odwołania do test.englishtests.pl i pesastro.englishtests.pl w kodzie, canonicale na pesastro                                          | średnie | Po migracji przeszukać bazę i kod pod kątem „englishtests” i podmienić na domenę produkcyjną                                   |
| `noindex, nofollow` na każdej stronie i `Disallow: /` w robots.txt                                                                     | średnie | Poprawne na etapie testów. Przy wdrożeniu usunąć jedno i drugie; to najczęstsza przyczyna znikania strony z Google po migracji |
| „Od 2006 r.” na stronie głównej, „od 2003 roku” w Profilu Firmy                                                                        | średnie | Ujednolicić; AI i Google źle oceniają sprzeczne dane o firmie                                                                  |
| Adres /?page_id=2618 linkowany wewnętrznie                                                                                             | niskie  | Canonical wskazuje stronę główną; podmienić link na właściwy adres                                                             |

### Lista kontrolna w dniu wdrożenia

- Usunięte `noindex` i `Disallow: /`; canonicale i mapa witryny na professionalenglish.com.pl.
- GA4/GTM i konwersje działają; w GSC wysłana nowa mapa witryny.
- Crawl całej strony po wdrożeniu: brak odwołań do englishtests.pl, brak błędów 404 i łańcuchów przekierowań.
- Ponowne sprawdzenie listy 68 adresów z GSC (200 lub 301) na produkcji.
- Przez 2–4 tygodnie kontrola raportu Indeksowanie i pozycji fraz „online” w GSC; porównanie z danymi bazowymi z sekcji 9.

### Nowa wersja a architektura ze strategii

- Oferta online to zajęcia 1:1 lub dla własnej grupy, bez otwartych grup online. Treści to jasno komunikują; strategia nie wymaga zmian.
- Cztery strony celują w podobne frazy: hub (szkoła językowa online), /angielski-online/ (kurs angielskiego online), /angielski-online-dla-doroslych/ i /angielski-online-lekcje-indywidualne/ (korepetycje online). Podział intencji jest sensowny; po wdrożeniu sprawdzić w GSC, czy na te same zapytania nie pokazują się zamiennie dwie strony.
- Fraza „angielski online” (~3 600/mc z audytu) ma teraz własny adres /angielski-online/; to realizuje rekomendację z audytu Pozycjonusz.

1 · Diagnoza

## Popyt jest, kliknięć prawie nie ma

**2 114**kliknięć ogółem, 120 376 wyświetleń, CTR 1,76%

**178**zapytań z „online” w top 1000 fraz z GSC

**12 630**wyświetleń tych zapytań (15% wyświetleń fraz)

**87**kliknięć z nich, CTR 0,69%, średnia pozycja 14,0

Dla porównania frazy brandowe (professional english school i warianty) dały 444 kliknięcia z 1 782 wyświetleń. Prawie połowę kliknięć z widocznych zapytań przynoszą ludzie, którzy już znają szkołę. Frazy „online” to w praktyce nowi klienci spoza Rzeszowa, a dziś strona ich niemal nie pozyskuje.

**Wyświetlenia zapytań „online” wg tematu (GSC, 3 miesiące)**

| Temat zapytań                         | Liczba zapytań | Wyświetlenia | Kliknięcia | CTR  | Średnia pozycja |
|---------------------------------------|----------------|--------------|------------|------|-----------------|
| Business English online               | 19             | 4096         | 1          | 0,0% | 13,7            |
| Kurs angielskiego online / z lektorem | 47             | 2483         | 31         | 1,2% | 15,3            |
| Angielski dla firm online             | 30             | 2342         | 0          | 0,0% | 14,8            |
| Szkoła językowa online                | 23             | 1679         | 28         | 1,7% | 13,5            |
| Egzaminy i certyfikaty online         | 22             | 734          | 3          | 0,4% | 20,4            |
| Kursy wakacyjne online                | 7              | 727          | 17         | 2,3% | 3,9             |
| Branżowy i techniczny online          | 21             | 378          | 1          | 0,3% | 12,9            |
| Dzieci i młodzież online              | 9              | 191          | 6          | 3,1% | 13,3            |

### Najważniejsze wnioski z danych

- **Business English i angielski dla firm online to 6 438 wyświetleń i 1 kliknięcie.** Średnia pozycja 13,7–14,8, czyli druga strona. To największa i najbardziej dochodowa (B2B) luka.
- **Ogólne frazy „szkoła językowa online” i „kurs angielskiego online (z lektorem)”** dają 4 162 wyświetlenia i 59 kliknięć. szkoła językowa online (568 wyśw., poz. 11,7) i kurs angielskiego online z lektorem (289 wyśw., poz. 7,8) są o krok od pierwszej strony.
- **Kursy wakacyjne online działają**: średnia pozycja 3,9, a wakacyjny kurs angielskiego dla dorosłych online ma pozycję 2,4. To dowód, że dedykowana podstrona z „online” w tytule i H1 wygrywa.
- **Problem CTR przy dobrych pozycjach**: toefl kurs online poz. 5,0 i 0 kliknięć ze 145 wyświetleń; angielski biznesowy b2b online poz. 5,0, 0 kliknięć. Strona jest widoczna, ale tytuł nie odpowiada na „online”.
- **Urządzenia**: desktop to 63% wyświetleń, ale CTR 0,96% i pozycja 12,7 (mobile: CTR 3,13%, poz. 8,3). Frazy B2B wpisuje się głównie z komputera w pracy, więc to właśnie tam strona przegrywa.
- **Miasto + online**: angielski biznesowy kurs online warszawa (167), … łódź (104), … kraków (88), nauka angielskiego online przemyśl (30). Klienci szukają zajęć online, ale dopisują swoje miasto.
- **Zapytania pisane jak pytania do AI**: jakie internetowe szkoły językowe mają zajęcia indywidualne? (97 + 74), … mają lekcje próbne? (51 + 11), jakie kursy językowe oferują próbne egzaminy maturalne online? (25). Taki ruch pochodzi z AI Mode / AI Overviews i wymaga treści w formie bezpośrednich odpowiedzi.

### Strony, które już łapią ruch „online”

| URL                                  | Klik. | Wyśw.  | CTR   | Poz. | Ocena                                                                    |
|--------------------------------------|-------|--------|-------|------|--------------------------------------------------------------------------|
| /kurs-business-english/              | 56    | 16 864 | 0,33% | 16,8 | Drugi URL witryny pod względem wyświetleń; główny kandydat do przebudowy |
| /cennik-szkola-jezykowa-rzeszow/     | 104   | 10 774 | 0,97% | 9,3  | Brak cen online (kursy językowe online cena poz. 30,8)                   |
| /kursy-jezyka-angielskiego-dla-firm/ | 8     | 8 465  | 0,09% | 8,0  | Fatalny CTR na 1. stronie; tytuł/opis do wymiany                         |
| /kursy-wakacyjne-online/             | 70    | 5 504  | 1,27% | 12,2 | Działa sezonowo, utrzymać pod stałym URL                                 |
| /egzamin-toefl/                      | 17    | 4 648  | 0,37% | 11,1 | Brak „online” w tytule mimo pozycji 5 na frazę online                    |
| /kursy-jezykowe-online-z-lektorem/   | 43    | 4 217  | 1,02% | 11,3 | Naturalny hub „szkoła językowa online”                                   |
| /kurs-technical-english/             | 35    | 3 449  | 1,01% | 12,4 | Łapie frazy branżowe (energetyka, gaz, inżynieria)                       |
| /kursy-jezykowe-dla-firm-2/          | 3     | 1 689  | 0,18% | 8,3  | Duplikat strony dla firm, kanibalizacja                                  |

2 · Przyczyny

## Pięć rzeczy, które trzymają frazy „online” na drugiej stronie

1.  **Strona mówi Google „Rzeszów”, a nie „cała Polska online”.**

    Kluczowe adresy (cennik, metoda, polkolonie, strona główna) są lokalne. Oferta online wygląda na dodatek do szkoły stacjonarnej, więc na ogólnopolskie frazy wygrywają szkoły typowo internetowe. Brakuje jasnego sygnału: „uczymy online w całej Polsce i za granicą”.

2.  **Jedna strona próbuje obsłużyć kilka intencji.**

    /kurs-business-english/ zbiera wyświetlenia na „angielski biznesowy online”, „dla firm online”, „dla menedżerów”, „b2b”. Ktoś szukający kursu dla siebie i dział HR szukający szkolenia dla zespołu potrzebują innej strony.

3.  **Duplikaty i kanibalizacja.**

    Dwie strony dla firm, dwie o metodzie komunikatywnej, dwa przewodniki po półkoloniach, dwie galerie, kilka wersji profili lektorów i szablony Elementora w indeksie. Sygnały rankingowe rozkładają się na kilka słabszych adresów.

4.  **Tytuły i opisy nie odpowiadają na „online”.**

    Pozycja 5–8 z CTR bliskim zera (TOEFL, dla firm, b2b) oznacza, że snippet nie przekonuje. Na desktopie, gdzie konkurencja jest silniejsza, efekt jest najmocniejszy.

5.  **Mało treści wspierających i linków.**

    /blog/ ma 17 wyświetleń w kwartale, artykuły „jak wybrać szkołę/kurs” po ~190 wyświetleń i 0 kliknięć. Brak tematycznego zaplecza o nauce online i brak zewnętrznych wzmianek o szkole jako szkole online.

3 · Architektura

## Jedna strona na jedną intencję, z hubem „online” na górze

Zamiast tworzyć nowe adresy od zera, wykorzystujemy URL-e, które już mają wyświetlenia, i dokładamy tylko strony pod intencje bez dopasowanej podstrony. Nowe adresy oznaczone na zielono.

    /  (strona główna: „Szkoła językowa Rzeszów i online”, blok „Kursy online w całej Polsce”)
    └─ /kursy-jezykowe-online-z-lektorem/   HUB · szkoła językowa online, kurs angielskiego online z lektorem
       ├─ /kurs-business-english/            angielski biznesowy online, Business English online (osoba prywatna)
       ├─ /kursy-jezyka-angielskiego-dla-firm/   angielski dla firm online, szkolenia dla pracowników online (HR, B2B)
       │    └─ /kursy-jezykowe-dla-firm-2/   → 301 na stronę wyżej
       ├─ /kurs-technical-english/           angielski techniczny online, dla inżynierów
       │    ├─ /angielski-dla-energetyki-online/    przemysł energetyczny, naftowy, gazowy
       │    └─ /angielski-dla-sprzedazy-i-marketingu-online/
       ├─ /angielski-online-indywidualnie/     lekcje 1:1 online, angielski indywidualnie online
       ├─ /kursy-wakacyjne-online/           sezon: aktualizacja w kwietniu, stały URL bez roku
       ├─ /egzamin-toefl/                    centrum egzaminacyjne ETS; „kurs TOEFL online” tylko przy realnej ofercie
       ├─ /kurs-matura-j-angielski/          + matura online, próbne matury online
       ├─ /angielski-dla-osmoklasistow/      + egzamin ósmoklasisty online
       ├─ /angielski-dla-dzieci-10-13-lat/ · /angielski-dla-mlodziezy/   + sekcja „zajęcia online”
       ├─ /test-j-angielski-online/          lead magnet: test poziomu A1–C2
       └─ /cennik-szkola-jezykowa-rzeszow/   + sekcja „Cennik kursów online”

- **Nowe strony twórz tylko pod realną ofertę.** Strony branżowe (energetyka, sprzedaż) mają sens, jeśli szkoła faktycznie prowadzi takie programy; to, że Google już łączy z nimi stronę, sugeruje, że temat jest obecny w treści.
- **Nie twórz stron „angielski online Warszawa/Kraków/Łódź”.** Takie podstrony to typowe doorway pages. Zamiast tego na hubie i stronie Business English dodaj sekcję „Uczymy online kursantów i firmy z całej Polski”, z nazwami miast i krótkimi case studies klientów spoza Rzeszowa.
- **Menu główne**: osobna pozycja „Kursy online” prowadząca do huba, z rozwijaną listą podstron. To najmocniejszy sygnał linkowania wewnętrznego, jaki strona może dać.

4 · On-page

## Nowe tytuły i opisy dla stron z największym potencjałem

Tytuł do ~60 znaków, fraza „online” na początku, konkretna korzyść w opisie. Elementy oferty w nawiasach kwadratowych wpisz tylko, jeśli są prawdziwe (np. lekcja próbna, cena od).

**Adres:** `/kurs-business-english/`  
**Tytuł:** Angielski biznesowy online – kurs Business English z lektorem  
**Opis:** Business English na żywo przez MS Teams: spotkania, negocjacje, prezentacje i e-maile. Zajęcia 1:1 i w małych grupach z całej Polski. \[Bezpłatna lekcja próbna\].  
**Długość / fraza:** tytuł 61 zn. · fraza: angielski biznesowy (kurs) online  
**Stan:** Dziś: poz. 16,8, CTR 0,33% przy 16 864 wyśw.

**Adres:** `/kursy-jezyka-angielskiego-dla-firm/`  
**Tytuł:** Kursy angielskiego dla firm online – szkolenia dla pracowników  
**Opis:** Szkolenia językowe dla zespołów online i stacjonarnie. Audyt językowy, program pod branżę, raporty postępów dla HR, faktura VAT. Zapytaj o ofertę dla firmy.  
**Długość / fraza:** tytuł 62 zn. · fraza: kurs angielskiego dla firm online  
**Stan:** Dziś: poz. 8,0, CTR 0,09% przy 8 465 wyśw.

**Adres:** `/kursy-jezykowe-online-z-lektorem/`  
**Tytuł:** Szkoła językowa online – kurs angielskiego z lektorem na żywo  
**Opis:** Ucz się angielskiego online z doświadczonym lektorem: dzieci, młodzież, dorośli i firmy. Ponad 20 lat doświadczenia. Sprawdź poziom testem online i zapisz się.  
**Długość / fraza:** tytuł 61 zn. · fraza: szkoła językowa online  
**Stan:** Dziś: poz. 11,3, CTR 1,02% przy 4 217 wyśw. Crawl 12/2026: strona nie ma H1 ani meta description.

**Adres:** `/egzamin-toefl/`  
**Tytuł:** Kurs TOEFL online – przygotowanie do egzaminu z lektorem  
**Opis:** Przygotowanie do TOEFL iBT online: wszystkie części egzaminu, próbne testy i strategie. Zajęcia indywidualne z lektorem, elastyczny grafik. Sprawdź terminy.  
**Długość / fraza:** tytuł 56 zn. · fraza: toefl kurs online  
**Stan:** Dziś: toefl kurs online poz. 5,0, 0 kliknięć. Aktualizacja 12/2026: strona opisuje centrum egzaminacyjne ETS; ten tytuł tylko, jeśli szkoła prowadzi kurs przygotowawczy online.

**Adres:** `/kurs-technical-english/`  
**Tytuł:** Angielski techniczny online – kurs dla inżynierów i przemysłu  
**Opis:** Technical English online dla inżynierów, energetyki, branży naftowej i gazowej. Słownictwo branżowe, dokumentacja, spotkania techniczne. Program pod Twoją firmę.  
**Długość / fraza:** tytuł 61 zn. · fraza: angielski techniczny online  
**Stan:** Dziś: poz. 12,4, CTR 1,01%

**Adres:** `/cennik-szkola-jezykowa-rzeszow/`  
**Tytuł:** Cennik kursów angielskiego – Rzeszów i online  
**Opis:** Aktualne ceny kursów 2026/27: zajęcia stacjonarne w Rzeszowie, kursy online w grupie i indywidualnie, szkolenia dla firm. \[Ceny od … zł za lekcję\].  
**Długość / fraza:** tytuł 45 zn. · fraza: kursy językowe online cena  
**Stan:** Dziś: kursy językowe online cena poz. 30,8

Stronę główną warto przemianować na „Szkoła językowa Rzeszów i online \| Professional English School”: zachowuje frazę lokalną i dokłada „online” na stronie z największym autorytetem (41 854 wyśw., poz. 8,0).

### Co musi się znaleźć na stronach online (szablon treści)

- **H1 z „online”** i pierwszy akapit, który od razu mówi: zajęcia na żywo z lektorem, z dowolnego miejsca w Polsce i za granicą.
- **„Jak wyglądają zajęcia online”**: platforma (MS Teams, Pearson English Connect), długość lekcji, wielkość grup, materiały, zadania domowe, co jeśli opuszczę zajęcia. Najlepiej z krótkim wideo lub zrzutami ekranu z lekcji.
- **Formy i ceny**: 1:1, grupa, firma, z ceną „od” lub zakresem. Brak ceny to najczęstszy powód wyjścia ze strony.
- **Lektorzy**: zdjęcia, kwalifikacje i linki do profili (E-E-A-T).

- **Dowody**: opinie z Google z cytatami kursantów online, logotypy i case studies firm (za zgodą klienta), liczba lat i kursantów.
- **Certyfikat**: czy i jaki kursant dostaje. Zapytania z „z certyfikatem” mają łącznie ok. 190 wyświetleń.
- **FAQ z odpowiedziami pisanymi wprost**, pytania z sekcji 6.
- **Jedno główne CTA** (test poziomu / konsultacja / lekcja próbna) powtórzone na górze i na dole.
- **Linki wewnętrzne** do huba, cennika, testu i 2–3 pokrewnych kursów, z opisowymi anchorami („kurs Business English online”, a nie „więcej”).

### Dane strukturalne

Dodaj `EducationalOrganization` (adres w Rzeszowie, `areaServed: PL`) na stronie głównej i `Course` z `hasCourseInstance` i `courseMode: "online"` na stronach kursów, plus `FAQPage` i `BreadcrumbList`. Google ograniczył wyniki rozszerzone dla kursów i FAQ, więc nie liczcie na dodatkowe elementy w wynikach; schema pomaga Google i systemom AI zrozumieć, że kurs jest online. W GSC widać wyświetlenia „Opisy produktów” (1 230, poz. 22,9). Sprawdź, które strony mają schema `Product`, i zostaw je tylko tam, gdzie dane o cenie są aktualne.

5 · Technika

## Porządki widoczne w raporcie Strony

Wszystkie adresy poniżej pojawiają się w eksporcie GSC, czyli Google je indeksuje i pokazuje.

| Problem                                                  | Adresy                                                                                                                                 | Działanie                                                        |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Duplikat strony dla firm                                 | /kursy-jezykowe-dla-firm-2/                                                                                                            | 301 → /kursy-jezyka-angielskiego-dla-firm/                       |
| Dwie strony o metodzie komunikatywnej, literówka w slugu | /kurs-jezyka-angielskiego-metoda-komunikatyna/ · /metoda-komunikatywna-angielski-rzeszow/                                              | Scal treść w jedną stronę, 301 z drugiej                         |
| Dwa przewodniki po półkoloniach                          | /przewodnik-polkolonii-czym-sa-i-dla-kogo/ · /przewodnik-polkolonii-letnich-czym-sa-i-dla-kogo/                                        | Scal, 301                                                        |
| Dwie galerie                                             | /galeria-zdjec-szkola-jezykowa/ · /szkola-jezykowa-galeria-zdjec/                                                                      | Scal, 301                                                        |
| Wersje profili lektorów                                  | /lektor-izabela/ · /lektor-izabela12/ · /lektor-iza/ · /lektor-kornelia/ · /lektor-kornelia1/                                          | Zostaw po jednym, 301 z pozostałych                              |
| Szablony i strony robocze                                | /lektorzy-template/ · /lektorzy-template1/ · /elementor-11017/ · /elementor-11108/ · /angielski-dla-dzieci-new/ · /qsm_quiz/…\_old111/ | Usuń (410) lub noindex i wyłącz z mapy witryny                   |
| Strony wewnętrzne dla klientów                           | /ankieta-dla-bsh/ · /spotkanie-ewaluacyjne/                                                                                            | noindex (ankieta dla klienta firmowego nie powinna być w Google) |
| Katalog wtyczki w indeksie                               | /wp-content/plugins/use-your-drive/vendors/ZipStream/                                                                                  | Zablokuj listowanie katalogów, usuń z indeksu                    |
| Nieaktualne regulaminy PDF                               | /wp-content/uploads/2022/…/Regulamin-Kursow.pdf · /2023/05/…regulamin-kursow-2023.pdf                                                  | 301 na aktualną stronę regulaminu                                |
| Możliwy stary adres TOEFL w indeksie                     | /przygotowanie-kurs-toefl-rzeszow (tytuł „Szkoła językowa Rzeszów”)                                                                    | Do sprawdzenia: 301 → /egzamin-toefl/                            |

- **Core Web Vitals na desktopie i mobile** (do sprawdzenia w PageSpeed Insights i raporcie GSC): strony na Elementorze bywają ciężkie, a frazy B2B przegrywają właśnie na desktopie.
- **Mapa witryny**: po porządkach wyślij ponownie i sprawdź w raporcie Indeksowanie, czy zostały tylko kanoniczne adresy.
- **Wersje językowe**: 1 971 wyświetleń z Wielkiej Brytanii i 1 954 z USA przy CTR 0,3%. Jeśli strona ma treści po angielsku, sprawdź `hreflang`; jeśli nie, to ruch Polonii, którą warto zaprosić wprost („uczymy online także Polaków za granicą”).

6 · Treści

## Treści, które budują temat „nauka online” i odpowiadają AI

Każdy artykuł linkuje do jednej strony ofertowej z sekcji 3. Dwa artykuły miesięcznie wystarczą, jeśli są konkretne i aktualizowane.

| Temat artykułu                                                                                              | Odpowiada na zapytania z GSC                                                                | Linkuje do                   |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|------------------------------|
| Jak wybrać szkołę językową online: 10 pytań przed zapisem (scalenie dwóch obecnych poradników „jak wybrać”) | najlepsza szkoła języka angielskiego online, pytania o zajęcia indywidualne i lekcje próbne | Hub online                   |
| Kurs angielskiego online czy stacjonarny? Porównanie efektów i kosztów                                      | kurs angielskiego online, kursy językowe online cena                                        | Hub, cennik                  |
| Business English na spotkania online: zwroty na calle, Teams i Zoom                                         | angielski w biznesie kurs online, kurs angielski na spotkaniach i negocjacjach online       | Business English             |
| Szkolenia językowe dla pracowników online: jak HR mierzy efekty                                             | szkolenia językowe dla pracowników online, angielski dla firm online                        | Dla firm                     |
| Rozmowa kwalifikacyjna po angielsku: pytania, odpowiedzi, przygotowanie online                              | szkoły angielskiego online przygotowujące do rozmów zawodowych                              | 1:1 online, Business English |
| Kurs online z certyfikatem: który certyfikat ma wartość dla pracodawcy                                      | kurs angielskiego online z certyfikatem (+5 wariantów)                                      | Hub, TOEFL                   |
| Jak przygotować się do TOEFL online w 8 tygodni                                                             | toefl kurs online, kursy toefl online                                                       | TOEFL                        |
| Egzamin ósmoklasisty z angielskiego: plan nauki online od października do maja                              | kurs angielskiego dla ósmoklasisty online (poz. 27)                                         | Ósmoklasiści                 |
| Próbna matura z angielskiego online: kiedy i jak                                                            | jakie kursy językowe oferują próbne egzaminy maturalne online?                              | Matura                       |

### Pytania do FAQ, zaczerpnięte z zapytań

Odpowiadaj pierwszym zdaniem wprost („Tak, prowadzimy…”), potem szczegóły. Taki format najłatwiej cytują AI Overviews i asystenci AI.

- Czy zajęcia online są indywidualne, czy w grupie?
- Czy mogę umówić bezpłatną lekcję próbną online?
- Czy kurs online kończy się certyfikatem?
- Ile kosztuje kurs angielskiego online?
- Na jakiej platformie odbywają się lekcje i czego potrzebuję?
- Czy mogę uczyć się online, mieszkając poza Rzeszowem albo za granicą?
- Czy przygotowujecie online do rozmowy kwalifikacyjnej lub matury (z próbnym egzaminem)?
- Jak wygląda szkolenie online dla całego zespołu w firmie?

7 · Off-page

## Autorytet szkoły online poza własną stroną

- **Profil Firmy w Google**: dodaj usługi „Kursy angielskiego online”, „Business English online”, „Szkolenia językowe dla firm online”; publikuj posty o ofercie online i zbieraj opinie, prosząc kursantów online o wspomnienie formy zajęć.
- **Katalogi i porównywarki szkół** z kategorią „online” (ogólnopolskie katalogi szkół językowych, serwisy szkoleń dla firm, bazy usług rozwojowych, np. BUR, jeśli szkoła tam działa).
- **Case studies B2B**: 2–3 opisy współpracy z firmami (za zgodą), publikowane u siebie i podsyłane do portali HR i branżowych jako artykuł ekspercki.
- **Partnerstwa**: Pearson (strona o Pearson English Connect już ma 4 299 wyświetleń), lokalne uczelnie i izby gospodarcze z linkiem do oferty dla firm.
- **Konkurenci do analizy linków** (dane Ahrefs z audytu Pozycjonusz): fluentbe.com (DR 44, 1 060 domen), talkersi.pl (DR 36, 781), elingwista.com (DR 26, 973) wobec professionalenglish.com.pl (DR 22, 671). Z ich profili wybrać 20–30 źródeł możliwych do odtworzenia: katalogi branżowe, portale lokalne i edukacyjne, partnerstwa, artykuły eksperckie. Pierwsze 5–10 linków w miesiącu 1–2, potem stały, umiarkowany przyrost.
- **Jakość zamiast liczby**: obecne najmocniejsze domeny linkujące (blogspot, appspot, yandex, similarweb) to w większości automatyczne wzmianki. Nie kupować pakietów linków.
- **Digital PR z danymi**: krótki raport „Jak Polacy uczą się angielskiego online w 2027” na podstawie ankiety wśród kursantów, który media i blogi HR chętnie cytują.

8 · Harmonogram

## Kolejność prac na 6 miesięcy

Jeśli nowa wersja strony (pesastro.englishtests.pl) wejdzie w ciągu najbliższych tygodni, zadania on-page z pierwszych dwóch kolumn są w niej w większości zrobione. Wtedy w tygodniach 1–2 priorytetem są błędy z listy w sekcji „Aktualizacja” i lista kontrolna wdrożenia, a poprawki na obecnej stronie można pominąć.

Tydzień 1–2

### Szybkie efekty

- H1 i meta description na hubie online, opis na /kursy-wakacyjne-online/
- Nowe tytuły i opisy dla stron z sekcji 4
- Nazwa i post z 27.05 w Profilu Firmy
- 301 z /kursy-jezykowe-dla-firm-2/, tytuł bloga
- „Kursy online” w menu głównym
- Widok w GSC z filtrem regex (sekcja 9)

Tydzień 3–6

### Strony pieniężne

- Przebudowa /kurs-business-english/ i /kursy-jezyka-angielskiego-dla-firm/ według szablonu treści
- Hub online z sekcją „cała Polska”
- Cennik kursów online
- FAQ i schema na tych stronach
- Pomiar konwersji w GA4/GTM
- Start link buildingu: analiza linków konkurencji, pierwsze 5–10 linków

Miesiąc 2–3

### Nowe strony i sekcje

- /angielski-online-indywidualnie/
- Strony branżowe, jeśli oferta istnieje
- Sekcje online: matura, ósmoklasiści, dzieci i młodzież (TOEFL tylko przy ofercie kursu)
- Test poziomu online jako lead magnet

Miesiąc 3–6

### Treści i autorytet

- 2 artykuły miesięcznie z sekcji 6
- Stały przyrost linków, case studies B2B, katalogi, opinie
- Grudzień: treści pod styczniowy szczyt „kurs angielskiego online”
- Kwiecień: aktualizacja /kursy-wakacyjne-online/

9 · Pomiar

## Jak mierzyć postęp

W GSC (Skuteczność → Zapytanie → Wyrażenie regularne) ustaw filtr `onlin|zdaln|internet|przez skype` i porównuj kwartał do kwartału. Osobno śledź klastry Business English i „dla firm”.

| Wskaźnik                                                 | Dziś (Q3 2026) | Cel po 6 mies.           |
|----------------------------------------------------------|----------------|--------------------------|
| Kliknięcia z zapytań „online” na kwartał                 | 87             | 400+                     |
| Średnia pozycja zapytań „online”                         | 14,0           | ≤ 8                      |
| Business English + dla firm online: średnia pozycja      | 13,7–14,8      | ≤ 7                      |
| CTR /kurs-business-english/                              | 0,33%          | ≥ 1,5%                   |
| CTR /kursy-jezyka-angielskiego-dla-firm/                 | 0,09%          | ≥ 2%                     |
| CTR na desktopie (cała witryna)                          | 0,96%          | ≥ 1,8%                   |
| Nowe jakościowe domeny linkujące                         | 0              | 15–25                    |
| Domain Rating (Ahrefs)                                   | 22             | 26+                      |
| Widoczność w AI (audyt Pozycjonusz)                      | 35/100         | cytowania w AI Overviews |
| Zapytania ofertowe z formularzy na stronach online (GA4) | do ustalenia   | pomiar od startu         |

**Skąd cel 400+:** gdyby klastry Business English, „dla firm” i ogólne „szkoła/kurs online” (10 600 wyświetleń) weszły do pierwszej piątki z CTR około 5%, dałyby ok. 530 kliknięć na kwartał. To szacunek rzędu wielkości, liczony tylko na widocznych zapytaniach; GSC ukrywa część rzadkich fraz, więc realny popyt jest większy. Przyrost oznaczałby ok. +20–25% całego ruchu z Google, w dodatku głównie z segmentu B2B.

**Kontekst sezonowy:** kliknięcia w kwartale były stabilne (lipiec 731, sierpień 642, wrzesień 678). Pierwsze efekty zmian tytułów zobaczysz po 2–4 tygodniach, efekty przebudowy treści po 2–3 miesiącach.

Źródło danych: eksport Google Search Console „Performance on Search”, typ wyszukiwania: sieć, ostatnie 3 miesiące (5.07–4.10.2026). Zapytania „online” wyodrębnione regułą `onlin|zdaln|internet` z 1 000 najczęstszych zapytań. Aktualizacja 12/2026: audyt Pozycjonusz „Diagnoza 360°” (dane Senuto, Ahrefs, Google) oraz crawl strony z 30.11 i 17.12.2026.
