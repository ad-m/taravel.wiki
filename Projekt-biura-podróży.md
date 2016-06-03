Autor: ad-m

##Założenia

Przyjęto, że poziomu pracownika system powinien umożliwiać: raportowanie oferowanych wycieczek i wycieczek w trakcie realizacji (wraz z listą klientów, którzy skorzystali z oferty), raportowanie klientów zapisanych na poszczególne wycieczki; edycję (dodawanie, usuwanie, modyfikowanie) oferty wycieczek, klientów; zatwierdzanie wycieczki. Z poziomu klienta system powinien umożliwiać: raportowanie oferty wycieczek, zapisanie się na daną wycieczkę.

W uzupełnieniu do przedstawionych wymogów w oparciu o własne doświadczenie co do organizacji wycieczek rozwinąłem aplikacje o niezależne ewidencjonowanie uczestników i klientów. Wówczas jeden klient może zamówić i opłacić wczasy dla całej rodziny.

W celu usprawnienia wyszukiwania wycieczek zamierzam aplikacje wzbogacić o elementy systemu informacji przestrzennej  (ang. *Geographic Information System*, GIS) poprzez wyszukiwanie wczasów najbliższych oczekiwanemu miejscu. Jak użytkownik wybierze na mapie Cergy (Francja), a oferujemy tylko wycieczkę do Paryża (50 minut od Cergy) to zostaje mu zamiennie zaoferowana.

Aplikacja ma charakter aplikacji webowej (ang. *web application*), czyli pracuje na serwerze i komunikuje się poprzez sieć komputerową z komputerem użytkownika (host) komputera z wykorzystaniem przeglądarki internetowej użytkownika, będącego w takim przypadku interaktywnym i uniwersalnym klientem aplikacji internetowej. 

## Wykaz procesów biznesowych realizowanych przez system
 - Zarządzanie użytkownikami
   - Obsługiwanie użytkownika
     - Uwierzytelnianie (logowanie)
     - Zmiana hasła użytkownika
     - Przypomnienie hasła użytkownika
     - Weryfikacja adresu e-mail
     - Rejestracja użytkownika
     - Edycja profilu użytkownika
     - Wyświetlanie listy użytkowników
     - Wyświetlanie profilu użytkownika
     - Szczegółowa kontrola uprawnień
     - Zarządzanie uprawnieniami użytkownika
   - Obsługiwanie adresów użytkownika
     - Wyświetlanie adresów zalogowanego użytkownika
     - Wyświetlanie adresów danego użytkownika
     - Aktualizacja nieużywanego adresu użytkownika
     - Usuwanie nieużywanego adresu użytkownika
 - Zarządzanie wycieczkami
   - Obsługa krajów wycieczek
     - Dodawanie kraju
     - Usuwanie kraju
     - Aktualizacja kraju
   - Obsługa lokalizacji wycieczek
     - Dodawanie lokalizacji wycieczek
     - Usuwanie lokalizacji wycieczek
     - Aktualizacja lokalizacji wycieczek
     - Prezentacja lokalizacji w formie mapy
   - Obsługa wycieczek
     - Wyświetlenie listy wycieczek
     - Wyświetlenie szczególowego opisu wycieczki
     - Prezentacja wycieczek w formie mapy
     - Wyszukiwanie wycieczek na podstawie lokalizacji
     - Wyszukiwanie wycieczek na podstawie lokalizacji i kraju
     - Dodawanie wycieczki
     - Usuwanie wycieczki
     - Aktualizacja wycieczki
   - Obsługa fotografii wycieczki
     - Dodawanie zdjęcia wycieczki
     - Usuwanie zdjęcia wycieczki
     - Zastąpienie zdjęcia wycieczki
     - Wyświetlenie galerii fotografii wycieczki

 - Zarządzanie zamówieniami
    - Obsługa zamówień
      - Wyświetlenie listy zamówień użytkownika
      - Wyszukiwanie zamówień
      - Wyświetlenie danych zamówienia
      - Rejestracja zamówienia użytkownika
      - Aktualizacja zamówienia
      - Usuwanie zamówienia
  - Obsługa ewidencji gości
     - Rejestracja gości
     - Usuwanie gości dla nieopłaconego zamówienia
     - Aktualizacja danych gościa dla nieopłaconego zamówienia
   - Obsługa płatności
     - Wyświetlenie stanu płatności zamówienia
     - Zarejestrowanie płatności przez uprawnionego 
     - Cofanie rejestracji płatności
     - Aktualizacja formy płatności
     - Zarządzanie formami płatności.

W przygotowaniu niniejszego wykazu i specyfikacji procesów biznesowych zgodnie z udzielonymi wskazówkami odwołano się do prezentacji audytu wybranych obszarów zarządzania systemami i zasobami IT w zakresie ePUAP, realizowanych w ramach projektu Budowa elektronicznej Platformy Usług Administracji Publicznej - ePUAP2  przygotowany na podstawie umowy nr 1/DKSiW/2015 zawartej pomiędzy Ministrem Cyfryzacji, a Centralnym Ośrodkiem Informatyki dnia 04.12.2015 r. 
Treść prezentacji jest dostępna na stronie Ministerstwa Cyfryzacji: https://mc.gov.pl/aktualnosci/sztab-kryzysowy-pracuje-nad-naprawa-epuap

##Wykorzystane technologie
Jako język aplikacji wykorzystałem Python. Jako referencyjny uznałem Python w wersji 2.7, jednak miałem również na uwadze kompatybilność dla Pythona 3.4.

Rozwój aplikacji wsparłem korzystając z frameworka Django w wersji 1.9.6. Jednak zapewniona jest kompatybilność wsteczna dla co najmniej Django <=1.8. Wykorzystałem również kilka bibliotek programistycznych, także własnego autorstwa, które rozwój aplikacji uczyniły jeszcze sprawniejszym. Wszystkie zostały wymienione w pliku `/requirements/production.txt` i `/requirements/local.txt`. 
 
W wyniku analizy oprogramowania nie zdecydowałem się na system bazodanowy MySQL i MariaDB ze względu na ograniczone wsparcie dla mechanizmów informacji przestrzeń. W przypadku obu silników nie jest zapewnione pełne wsparcie dla standardu „SQL with Geometry Types” zaproponowanego przez OGC (https://www.percona.com/blog/2016/02/03/new-gis-features-in-mysql-5-7/ [dostęp 7 kwietnia 2016 roku]) W przypadku MySQL-a 5.6 i MariaDB nie został wdrożony żaden mechanizm składowania danych, który jednocześnie zapewniałby integralność danych i możliwość tworzenia indeksów dla tabel z danymi geograficznymi (https://mariadb.com/kb/en/mariadb/gis-features-in-533/ [dostęp 7 kwietnia 2016 roku]).

## Ograniczenia
Istnieje ograniczona możliwość zmiany silników zarządzania bazami danych, pomimo wykorzystania frameworka Django ze względu na silne uzależnienie od `GeoDjango` i wykorzystywanie obiektów typu `Spatial`.

## Model bazy danych
Model bazy danych zawierający informacje na temat tabel, kolumn, kluczy głównych i obcych, a także relacji został opublikowany pod zamieszczony w pliku `/model.svg` dostępnym w repozytorium projektu.

## Kod SQL tworzący model danych w SZBA
W odniesieniu do tego punktu pragnę wskazać, że ze względu na wykorzystanie frameworka Django wyposażonego w mechanizm ORM wyposażony w mechanizm migracji nie wykorzystywałem w toku zwyczajnego rozwoju aplikacji kodu SQL tworzącego model danych. Zamiast tego wykorzystywałem kod Python odwołujący się do frameworka Django tworzący automatycznie kod SQL odpowiedni dla wybranego w konfiguracji aplikacji systemu SZBA.
Jednakże w repozytorium projektu w pliku `/dump.sql` zamieściłem odpowiedni eksport z SZBA.
## Wykaz funkcjonalności oferowanej przez projekt
W zakresie wykazu funkcjonalności oferowanej przez projekt pragnę wskazać, że w dominującym stopniu wypływa on z wykazów procesów biznesowych realizowanych przez system.
Ponadto aplikacja została wyposażona w pełni funkcjonalny panel administracyjny oferujący zarządzanie wszystkimi istotnymi elementami aplikacji i manipulowanie zgromadzonymi danymi z uwzględnieniem logiki działania aplikacji. 
Mechanizm kontroli uprawnień zapewnia możliwość tworzenia grup użytkowników, o określonych uprawnieniach, a następnie przypisywanie tych grup do użytkowników, ewentualnie przypisanie uprawnień do konkretnych użytkowników. Nadawane uprawnienia dotyczą *de facto* poszczególnych akcji w celu elastycznego podejścia do struktury firmy i dotychczas przyjętego podziału odpowiedzialności. 
## Zrzuty ekranu z działania projektu
Zrzuty ekranu z działania projektu zostały zapisane w repozytorium projektu w katalogu `/screenshot`.

## Kierunki dalszego rozwoju projektu
W mojej ocenie pokrycie testami automatycznymi projektami automatycznymi jest niedostateczne dla projektu biznesowego. W celu usprawnienia rozwoju projektu w przyszłości należy uzupełnić pokrycie testami automatycznymi.
Należy w dalszym ciągu dbać o aktualizacje bibliotek projektu.
Należy również dokonać szczegółowej analizy prawnej dla wykorzystania takiego projektu z uwzględnieniem specyfiki kraju w jakim jest wdrożony np. ze względu na wymogi ochrony danych osobowych, uzyskanie niezbędnych zgód, akceptacji regulaminów, co wykraczało poza niniejszy projekt, więc nie zostało uwzględnione. 
Należy wdrożyć i zweryfikować poprawność funkcjonowania mechanizmy przechowywania danych plikowych aplikacji w usługach storage obiektowego np. S3, e24files.
Z całą pewnością wdrożenie biznesowe aplikacji będzie wymagało dostosowanie wyglądu do potrzeb użytkownika. Jednak nie powinno być to wymagające ze względu na wykorzystanie systemu szablonów. 
