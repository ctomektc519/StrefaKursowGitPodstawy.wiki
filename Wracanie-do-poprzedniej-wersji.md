“no branch” najczęściej występuje kiedy przełączasz się na gałąź zdalną (np. git checkout origin/master), albo podczas jakichś dziwnych perturbacji przy merge’ach.

Nigdy nie miałem takich przygód, ale w gicie (chyba :wink: nic nie ginie, więc prawdopodobnie będziesz mógł odzyskać commity. Przy “no branch” commity są dalej wrzucane do repozytorium, ale ani HEAD, ani żadna gałąź nie są ustawione na ostatni z nich.

Żeby je odzyskać musisz tylko znać ich nazwy. Spróbuj zobaczyć co pokazuje git log:

# --all pokazuje commity ze wszystkich gałęzi git log --all
Jeżeli będą tam owe commity, to skopiuj sobie nazwę ostatniego i stwórz na jego podstawie nową gałąź:

# oczywiście recovery, to może być dowolna nazwa nowej gałęzi git checkout -b recovery nazwa_commita
Jeżeli się uda, to powinieneś mieć gałąź, która jest ustawiona na ten commit. Wtedy wystarczy zrobić:

git checkout master git merge recovery
Daj znać jak poszło, jeżeli będzie sypać jakimiś błędami, to może uda się coś lepszego wymyślić.``