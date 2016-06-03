Model bazy danych zawierający informacje na temat tabel, kolumn, kluczy głównych i obcych, a także relacji został opublikowany pod zamieszczony w pliku `/model.svg` dostępnym w repozytorium projektu.

## Kod SQL tworzący model bazy danych
Pragnę wskazać, że ze względu na wykorzystanie frameworka Django wyposażonego w mechanizm ORM wyposażony w mechanizm migracji nie wykorzystywałem w toku zwyczajnego rozwoju aplikacji kodu SQL tworzącego model danych. Zamiast tego wykorzystywałem kod Python odwołujący się do frameworka Django tworzący automatycznie kod SQL odpowiedni dla wybranego w konfiguracji aplikacji systemu SZBA.
Jednakże w repozytorium projektu w pliku `/dump.sql` zamieściłem odpowiedni eksport z SZBA.
## Wykaz funkcjonalności oferowanej przez projekt
W zakresie wykazu funkcjonalności oferowanej przez projekt pragnę wskazać, że w dominującym stopniu wypływa on z wykazów procesów biznesowych realizowanych przez system.
Ponadto aplikacja została wyposażona w pełni funkcjonalny panel administracyjny oferujący zarządzanie wszystkimi istotnymi elementami aplikacji i manipulowanie zgromadzonymi danymi z uwzględnieniem logiki działania aplikacji. 
Mechanizm kontroli uprawnień zapewnia możliwość tworzenia grup użytkowników, o określonych uprawnieniach, a następnie przypisywanie tych grup do użytkowników, ewentualnie przypisanie uprawnień do konkretnych użytkowników. Nadawane uprawnienia dotyczą *de facto* poszczególnych akcji w celu elastycznego podejścia do struktury firmy i dotychczas przyjętego podziału odpowiedzialności.