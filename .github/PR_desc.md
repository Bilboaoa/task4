# Zadanie 1
Podsumowanie raportu wygenerowanego przy pomocy Trivy
```shell
docker run --rm \
    -v /var/run/docker.sock:/var/run/docker.sock \
    aquasec/trivy image myapp:latest
```
można zobaczyć poniżej.
![img](./labImg/zad1-1.png)
![img](./labImg/zad1-2.png)

Widać więc wiele potencjalnych zagrożeń w programie. 
# Zadanie 2
Uruchomiono komendę:
```shell
docker run --rm \
    -v "$(pwd)":/src \
    returntocorp/semgrep semgrep scan
```
W wyniku:
![img](./labImg/zad2-1.png)
![img](./labImg/zad2-2.png)
![img](./labImg/zad2-2.png)

Skan ten pokazuje konkretne linijki w kodzie, które zostały wykryte przez reguły dla konkretnych języków. W efekcie wykrył 14 blokujących podatności, takich jak brak instrukcji USER w głównym pliku Dockerfile

# Zadanie 3
Dodałem workflow .github/workflows/security-scan.yml. Zaimplementowane w nim są:
- budowanie obrazu dockera
- uruchomienie scanowania z Trivy
- uruchomienie statycznej analizy kodu Semgrep SAST
- możliwość ponownego uruchomienia skanowania przy użyciu nowego labelu "run_scan"
- zamieszczenie wyniku wyniku analizy kodu Semgrep SAST w artefaktach

Przykładowe uruchomienie dla "run_scan" znajduje się [tutaj](https://github.com/Bilboaoa/task4/actions/runs/47166292297/job/144467181279?pr=1).

Warto zaznaczyć, że wynik Semgrep SAST będzie inny w porównaniu z zadaniem drugim, ponieważ jest tutaj użyta konfiguracja *p/security-audit*.

Aby obraz mógł się zbudować został zmieniony Dockerfile, a dokładniej obraz openjdk:
```shell
FROM openjdk:11.0.13-jdk-slim
```
# Zadanie 4
OWASP ZAP został uruchomiony przy użyciu komendy:
```shell
docker run -u zap --network="host" -v $(pwd):/zap/wrk/:rw -i zaproxy/zap-stable zap-baseline.py \
  -t http://localhost:8080 \
  -r zap_report.html
```
Podsumowania:
![img](./labImg/zap1.png)

W raporcie wykazano 0 alertów High, 4 Medium, 6 Low oraz 3 Informational:
- 4 Medium: brak tokenów Anti-CSRF w formularzach POST (/students/new oraz edycja studenta), przekazywanie identyfikatora sesji w adresie URL (;jsessionid=...), brak nagłówka Content-Security-Policy (CSP) oraz brak ochrony przed Clickjackingiem (X-Frame-Options / frame-ancestors)
- 6 Low: brak atrybutu SameSite dla ciasteczka JSESSIONID oraz systemowy brak nagłówków bezpieczeństwa (X-Content-Type-Options, Permissions-Policy, Cross-Origin-Embedder-Policy, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy).
- 3 Informational: wykrycie mechanizmu sesji (JSESSIONID), nowoczesnych linków SPA oraz brak dyrektyw wyłączających cache'owanie odpowiedzi.

Podatności wykryte przez DAST (ZAP), a niewykryte przez SAST/SCA:
- Brak ochrony przed CSRF: Formularze POST (dodawanie i edycja studenta) nie zawierają tokenów Anti-CSRF.
- Błędy zarządzania sesją: Identyfikator sesji jest przekazywany w adresie URL (;jsessionid=...), a ciasteczko JSESSIONID nie ma ustawionego atrybutu SameSite.
- Brak nagłówków bezpieczeństwa HTTP: Serwer nie zwraca nagłówków Content-Security-Policy (CSP), X-Frame-Options (ochrona przed Clickjackingiem), X-Content-Type-Options, Permissions-Policy oraz nagłówków izolacji Cross-Origin.
- Brak kontroli cache'owania: Odpowiedzi HTTP nie mają dyrektyw Cache-Control, przez co serwery proxy mogą przechowywać potencjalnie wrażliwe dane.

Wyniki wszystkich trzech narzędzi nie pokrywają się, lecz wzajemnie uzupełniają, wykrywając luki na zupełnie różnych warstwach aplikacji. Trivy ujawnił największe ryzyko w komponentach zewnętrznych, Semgrep wskazał błędy w samym kodzie i konfiguracji Dockera, a ZAP wykrył błędy w warstwie HTTP i zarządzaniu sesją, które są niewidoczne dla skanerów statycznych.

Różnice w wynikach są spowodowane faktem, że OWASP ZAP działa w modelu black-box na uruchomionej aplikacji. Analizuje rzeczywiste odpowiedzi HTTP, wyrenderowany kod HTML, ciasteczka i zachowanie serwera w czasie rzeczywistym. Semgrep z kolei działa w modelu white-box na statycznym kodzie źródłowym. Nie uruchamia aplikacji. Trivy za to ogranicza się do porównywania wersji pakietów systemowych i bibliotek zewnętrznych z bazami znanych podatności CVE.