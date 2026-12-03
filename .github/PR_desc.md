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

# Zadanie 4