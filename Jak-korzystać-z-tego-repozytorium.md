# Jak korzystać z tego repo
Zawartość:
* [Parę słów do grafików](#parę-słów-do-grafików)
* [Zasady korzystania z gita](#zasady-korzystania-z-gita)
* [Jak używać gita](#jak-używać-gita)
* [Workflow](#workflow)
* [Czegoś tu brakuje/Nie działa](#czegoś-tu-brakujenie-działa)

## Parę słów do grafików
W folderze z projektem umieszczamy tylko pliki, które Unreal Engine przyjmuje, więc wszelkie *.psd, *.blend itp. najlepiej przechowujcie u siebie albo na jakimś cloud'zie.

Jeżeli mimo wszystko chcecie coś przechować w repo to utworzymy jakiś folder w głównym katalogu, tylko miejcie z tyłu głowy, że **niekoniecznie wszystkie rzeczy graficzne wejdą**. Jak wpychałem ten projekt to wyszedł warning:
```
remote: warning: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
remote: warning: See http://git.io/iEPt8g for more information.
remote: warning: File Slyfox/Content/StarterContent/HDRI/HDRI_Epic_Courtyard_Daylight.uasset is 69.01 MB; this is larger than GitHub's recommended maximum file size of 50.00MB
```

Informacja z help'a GitHub'a:
>Conditions for large files
>
>GitHub will warn you when pushing files larger than 50 MB. You will not be allowed to push files larger than 100 MB.

## Zasady korzystania z gita
Pracując z gitem **nie dopuszczamy** do sytuacji, w której kilka osób pracuje nad jednym plikiem, bo powstają konflikty, których (w naszym przypadku) nie da się rozwiązać.

Nigdy nic nie pakujemy na gałąź **master** ta gałąź ma być najstabilniejsza w całym projekcie. Zrobiłem zabezpieczenie, więc niczego nie wypchniecie na ten branch bo wyskoczy wam błąd, ale pamiętajcie o tym.

Spacje i polskie znaki mogą być **tylko i wyłącznie** w issue lub wiadomości commita (git commit -m "spacje i polskie znaki") jak potrzebujecie spacji w nazwie branch'a to używamy snake case *moja_nazwa_brancha*. Pamiętajcie że mimo wszystko preferowane jest używanie języka angielskiego :).

## Jak używać gita
1. Ściągamy projekt z repozytorium:
```bash
git clone https://github.com/xkazeshinix/slyfox.git
```

2. Ustawiamy nasze dane dla git'a:
```bash
git config --global user.name "Jan Nowak"
git config --global user.email jannowak@example.com
```

3. Ściągamy listę gałęzi (branches):
```bash
git fetch
```

4. Zmieniamy gałąź (branch) na **testing** [po ściągnięciu domyślnie jesteśmy na gałęzi **master**]:
```bash
git checkout testing
```

5. Ściągamy wszystkie zmiany z aktualnej gałęzi:
```bash
git pull
```

6. Na tym etapie mamy aktualny projekt więc możemy stworzyć swojego brancha [odbijamy od gałęzi **testing**]:
```bash
git branch nasz_branch testing
```

7. Zmieniamy branch:
```bash
git checkout nasz_branch
```

8. Po wprowadzeniu zmian dodajemy pliki (do systemu śledzenia git'a) na których pracowaliśmy:
```bash
git add sciezka/do/zmienianego/pliku
...
```

9. Robimy commit (czyli pakujemy zmiany)
```bash
git commit -m "tutaj pisze co zrobilem"
```

10. Wypychamy zmiany do repozytorium:
```bash
git push
```

11. Jeżeli uznamy, że to wszystko co chcielibyśmy zrobić na tym branch'u to wchodzimy na **stronę>nasz branch>create pull request** i tam wybieramy docelowego branch'a na testing (zmieniamy z master na testing).

## Workflow
Chcąc zrobić jakąś zmianę tworzymy issue [tutaj ](https://github.com/xkazeshinix/slyfox/issues), a następnie tworzymy swoją gałąź. W issue piszemy co będziemy robić (np. dodawać, poprawiac itp.)

## Czegoś tu brakuje/Nie działa
Jak czegoś brakuje albo coś nie działa to dajcie mi znać.