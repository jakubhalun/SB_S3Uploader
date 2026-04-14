# Copilot Instructions

## Kontekst projektu
- To repozytorium zawiera aplikację **Spring Boot (Java 11)** do przesyłania plików do **Amazon S3**.
- Warstwa web korzysta z **Spring MVC + Thymeleaf**.
- Integracja z AWS jest oparta o **AWS SDK for Java v1** (`com.amazonaws:aws-java-sdk`).

## Ogólne zasady
- Preferuj rozwiązania bezpieczne, czytelne i łatwe do utrzymania.
- Szanuj obecną strukturę projektu i styl kodu (pakiety `pl.halun.tools.s3upload...`).
- Wprowadzaj możliwie małe, celowane zmiany zamiast szerokich refaktoryzacji.
- Jeśli wymaganie jest niejednoznaczne, wybierz najbezpieczniejszą interpretację i jasno opisz założenia.

## Zasady dla Spring Boot
- Trzymaj odpowiedzialności rozdzielone:
  - kontrolery: obsługa HTTP,
  - konfiguracja: beany i ustawienia,
  - logika biznesowa: osobne klasy/serwisy (gdy to uzasadnione).
- Korzystaj z mechanizmów Spring zamiast ręcznego „spinania” obiektów.
- Waliduj dane wejściowe i obsługuj błędy w sposób przewidywalny (spójne komunikaty, właściwe kody HTTP).
- Nie dodawaj „magicznych” stałych — preferuj konfigurację przez `application.properties`.

## Zasady dla integracji z AWS/S3
- **Nigdy** nie umieszczaj sekretów w repozytorium (klucze, tokeny, hasła, pełne URL-e z poświadczeniami).
- Zakładaj, że poświadczenia są dostarczane przez:
  - zmienne środowiskowe,
  - profile AWS,
  - bezpieczne mechanizmy uruchomieniowe.
- Nie loguj danych wrażliwych ani pełnych danych uwierzytelniających.
- Przy uploadzie plików uwzględniaj:
  - podstawową walidację (np. pusty plik),
  - sensowną obsługę błędów klienta AWS,
  - komunikaty możliwe do pokazania użytkownikowi bez ujawniania szczegółów infrastruktury.

## Jakość kodu Java
- Używaj czytelnych nazw klas, metod i zmiennych.
- Unikaj zbyt dużych metod i głębokiego zagnieżdżenia.
- Preferuj jawny, prosty kod nad „sprytne” skróty.
- Komentarze dodawaj tylko wtedy, gdy realnie wyjaśniają decyzję projektową.

## Frontend (Thymeleaf)
- Zachowuj prostotę widoków (`upload.html`, `status.html`) i semantyczny HTML.
- Nie dodawaj ciężkich zależności frontendowych bez wyraźnej potrzeby.
- Komunikaty dla użytkownika mają być krótkie i jednoznaczne.

## Zależności i kompatybilność
- Minimalizuj liczbę nowych bibliotek.
- Jeśli standardowa biblioteka JDK/Spring wystarcza — nie dodawaj nowych dependency.
- Proponując większe zmiany technologiczne (np. migracja AWS SDK), oznacz je jako osobny, świadomy krok.

## Testy i weryfikacja
- Jeśli zmiana wpływa na logikę, zaproponuj adekwatny test (jednostkowy lub integracyjny).
- Nie dodawaj testów pozornych, które nie sprawdzają realnego zachowania.
- Przed zakończeniem pracy uruchom dostępne polecenia weryfikacyjne (co najmniej build/test, jeśli możliwe).

## Czego unikać
- Nie dodawaj martwego kodu, placeholderów ani nieużywanych helperów.
- Nie przenoś logiki biznesowej do widoków.
- Nie zmieniaj publicznego zachowania endpointów bez wyraźnej potrzeby.
- Nie wykonuj destrukcyjnych operacji na repozytorium bez jednoznacznego polecenia użytkownika.
