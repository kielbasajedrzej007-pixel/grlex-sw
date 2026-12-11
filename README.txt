GRLEX SW – prototyp aplikacji PWA

CO ZAWIERA
- własne zakładki: dodawanie, zmiana nazwy i usuwanie
- dodawanie plików PDF, DOCX, TXT, MD i HTML
- lokalny zapis dokumentów w IndexedDB przeglądarki
- wyszukiwanie w nazwach, notatkach i wyodrębnionej treści
- podgląd tekstu, udostępnianie oryginalnego pliku
- eksport i import całej biblioteki do pliku JSON
- interfejs po polsku, dostosowany do telefonu
- podstawowa pamięć podręczna aplikacji (PWA)

WAŻNE OGRANICZENIA PROTOTYPU
- Dane są lokalne dla konkretnej przeglądarki i jej danych witryny. Nie czyść danych przeglądarki bez wcześniejszego eksportu kopii.
- Dla PDF i DOCX ekstrakcja tekstu korzysta z bibliotek ładowanych z CDN, więc przy pierwszym dodawaniu takiego pliku potrzebny jest internet. Sam dokument jest zapisywany lokalnie.
- Jeżeli biblioteki ekstrakcji nie są dostępne, plik nadal zostanie zapisany, ale jego treść może nie być przeszukiwana.
- PDF jest udostępniany jako oryginalny plik. Drukowanie do PDF można wykonać z funkcji drukowania przeglądarki dla treści tekstowej.
- Prototyp nie pobiera automatycznie oficjalnej bazy prawa ani nie potwierdza aktualności aktów. Status i wersję aktu należy sprawdzić w oficjalnym źródle.
- Dane nie są synchronizowane ani wysyłane do chmury. Kopia zapasowa jest plikiem, który samodzielnie udostępniasz.

JAK URUCHOMIĆ NA ANDROIDZIE
1. Rozpakuj ZIP na komputerze lub telefonie.
2. Umieść zawartość folderu na hostingu statycznym HTTPS (np. własny serwer). Hosting udostępnia tylko pliki aplikacji; dokumenty użytkownika pozostają w pamięci lokalnej telefonu.
3. Otwórz adres HTTPS w Chrome na Androidzie.
4. W menu Chrome wybierz „Dodaj do ekranu głównego” / „Zainstaluj aplikację”.
5. Uruchom GRLEX SW z ikony. Dodane dokumenty zapisują się w pamięci przeglądarki tej instalacji.

Można też uruchomić index.html w przeglądarce do testów, ale instalacja PWA i service worker wymagają HTTPS lub localhost.

NOWA FUNKCJA: POBIERANIE AKTÓW Z INTERNETU
W dolnym pasku aplikacji wybierz „Internet”. Wpisz fragment tytułu lub nazwę aktu i wybierz „Szukaj”. Wyniki pochodzą z API ELI Sejmu RP. Przy wybranym wyniku naciśnij „Pobierz do biblioteki”, aby zapisać dostępny PDF i/lub tekst aktu lokalnie na telefonie. Pobrana treść trafia do wyszukiwarki biblioteki.

Uwaga: pobieranie z internetu wymaga połączenia z siecią. Dostępność PDF/HTML zależy od konkretnego aktu. Status i teksty w bazie ELI/ISAP mają charakter informacyjny; w sprawach wymagających pewności prawnej należy zweryfikować akt w urzędowym publikatorze. Aplikacja nie obejmuje automatycznie aktów wewnętrznych Służby Więziennej ani wszystkich aktów prawa miejscowego.


AKTUALIZACJA: GOOGLE I WYBÓR KATALOGU
- Zakładka „Internet” zawiera wyszukiwanie przez Google. Wyniki otwierają się w przeglądarce domyślnej Androida.
- Aby otwierać je w Chrome, ustaw Google Chrome jako domyślną przeglądarkę w ustawieniach Androida (Ustawienia > Aplikacje > Aplikacje domyślne > Aplikacja przeglądarki).
- Bezpośrednie pobieranie do biblioteki działa dla aktów udostępnianych przez oficjalne API ELI Sejmu RP. Wybierz zakładkę w polu „Zapisuj pobrane akty domyślnie w zakładce”, a następnie użyj wyszukiwarki ELI i przycisku „Pobierz do biblioteki”.
- Google jest wyszukiwarką stron, a nie źródłem gwarantującym urzędowy lub aktualny tekst aktu. Dla bezpieczeństwa prawnego weryfikuj źródło i status aktu w ELI/Dzienniku Ustaw.
