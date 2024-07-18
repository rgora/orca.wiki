# Praca zdalna w WCSS

Szczegółowy podręcznik na [stronie KDM](https://man.e-science.pl/pl/kdm/bem2). Aby połączyć się z komputerem Bem:

```
ssh user_name@ui.wcss.pl
```

Podstawowe polecenia dostępne są w pliku [unix.pdf](../blob/master/doc/unix.pdf)

## Zlecanie zadań
Rezerwacja "letni-oboz" - aktywna 17.07 oraz 18.07 w godzinach 13:00 - 15:00
Na potrzeby rezerwacji przyznano 1 węzeł CPU na wyłączność (48 rdzeni CPU, 191Gb lub 383Gb pamięci RAM w zależności od przyznanego węzła), bez dodatkowych ograniczeń na ilość zasobów per użytkownik. Rezerwacje zostały przyznane wszystkim użytkownikom usługi hpc-rwgora-1719069927.

Aby skorzystać z rezerwacji, przy zlecaniu komendy srun należy dodać opcje `--reservation <XXX> -p short` , gdzie <XXX> to nazwa odpowiedniej rezerwacji. Przykładowo, aby podczas jutrzejszych zajęć rozpocząć sesję interaktywną, można skorzystać z następującej komendy:

```
$ srun -N 1 -c 1 -t 01:00:00 --mem 4GB -p short --reservation letni-oboz --pty /bin/bash
```
​
W przypadku korzystania ze skryptów wsadowych oraz komendy sbatch, należy również użyć odpowiednich opcji dotyczących rezerwacji.

Informacje o rezerwacjach można sprawdzić za pomocą komendy:

```
$ scontrol show reservations
```
Po zajęciach, użytkownicy mogą zlecać zadania w tradycyjnych kolejkach bez rezerwacji (tzn. nie powinni używać opcji  `--reservation <XXX>`, bo zadania będą czekać dopiero na uruchomienie rezerwacji, tj. piątek 13:00). 
​
​2. Konta będą aktywne i będą miały dostęp do usługi maksymalnie do końca trwania usługi, tj. siepień 2025.
​
3. Jeśli chodzi o korzystanie z ORCA, to chyba najprostszym rozwiązaniem będzie zlecanie zadań za pomocą skryptu `sub-orca`:
​
``` 
$ sub-orca
orca-5.0.3 @ WCSS
 
Usage: /usr/local/bin/bem2/sub-orca PARAMETERS FILE
Parameters:
        -p PARTITION             Set partition (queue). Default = normal
        -n NODES                 Set number of nodes. Default = 1
        -c CORES                 Up to 48. Default = 6
        -m MEMORY                In GB, up to 180 (must be integer value). Default = 30
        -t TIME_LIMIT            In hours. Default = 12
        -r RESERVATION           Set reservation. Default =
        -A SERVICE               charge job to specified SERVICE (default = default Service)
```

4. Szybkie zadania interaktywne (poza rezerwacją) mogą być uruchamiane komendą `sub-interactive`
