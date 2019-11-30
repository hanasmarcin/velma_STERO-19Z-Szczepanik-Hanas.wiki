# Projekt 1.
## Treść zadania:
Należy napisać program sterujący robotem _Velma_, który spowoduje, że robot chwyci słoik znajdujący się na jednym stole i przeniesie go na środek drugiego stołu.

Dodatkowe założenia:
* obiekt znajduje się w przestrzeni operacyjnej _Velmy_
* położenie obiektów (przedmiotu i stołów) otrzymywane jest z _Gazebo_
* obiekt ma zostać chwycony bez względu na jego orientację w płaszczyźnie XY

## Realizacja projektu:
### Stworzony świat:
Świat został stworzony poprzez edycję istniejącego już świata `cabinet.world`. Została z niego usunięta szafka, dodano słoik i nieznacznie zmieniono położenie stołu i półki na książki. Zapisano go pod nazwą `tables.world`. Przed rozpoczęciem pracy nad projektem stworzono mapy (korzystając ze skryptu z Laboratorium 1. cz. 2 - `lab1_2.py`) - tables.ot i tables.bt, które będą wykorzystywane przez planer.
### Algorytm realizowany w programie:
