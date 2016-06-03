Model bazy danych zawierający informacje na temat tabel, kolumn, kluczy głównych i obcych, a także relacji został opublikowany pod zamieszczony w pliku `/model.svg` dostępnym w repozytorium projektu.

## Kod SQL tworzący model bazy danych
Pragnę wskazać, że ze względu na wykorzystanie frameworka Django wyposażonego w mechanizm ORM wyposażony w mechanizm migracji nie wykorzystywałem w toku zwyczajnego rozwoju aplikacji kodu SQL tworzącego model danych. Zamiast tego wykorzystywałem kod Python odwołujący się do frameworka Django tworzący automatycznie kod SQL odpowiedni dla wybranego w konfiguracji aplikacji systemu SZBA.
Jednakże w repozytorium projektu w pliku `/dump.sql` zamieściłem odpowiedni eksport z SZBA.