#TODO: Grafika + ewentualnie poprawa/dodanie opisu algorytmu
# Projekt 2.
## Treść zadania:
Należy napisać program, który sprawi, że _Velma_ otworzy drzwi szafki (jedne, o około 90 stopni).

Dodatkowe założenia:
* szafka znajduje się w przestrzeni operacyjnej _Velmy_
* położenie szafki otrzymywane jest z _Gazebo_ - szafka może być przesuwana


## Realizacja projektu:
### Wykorszystany świat:
Wykorzystano świat - `cabinet.world`.
## Stworzona mapa
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-38-13.png?raw=true)

### Uruchomienie 
* `roscore`
* `roslaunch stero_velma velma_system_stero.launch world_name:=worlds/cabinet.world`
* `roslaunch velma_ros_plugin velma_planner.launch` - uruchomienie wtyczki planera
* `rosrun octomap_server octomap_server_node cabinet_map.ot` - wczytanie mapy
* `roslaunch stero_velma proj2_utils.launch` - publikowanie koniecznych _Tf_
* `roslaunch rcprg_gazebo_utils gazebo_client.launch` - klient _Gazebo_, podgląd symulatora
* `rosrun velma_task_cs_ros_interface initialize_robot.py`
<br/> Należy odczekać aż powyższy program zostanie zrealizowany, zanim przejdzie się do kolejnego punktu.
* `rosrun stero_velma proj2.py`

Dodatkowo w celu wizualizacji w _RVIZ_:
* `rosrun rcprg_ros_utils run_rviz.sh`
### Algorytm realizowany w programie:
Algorytm w całości realizowany jest w programie napisanym w skrypcie: `proj2.py`.
1. Inicjalizacja interfejsu _Velmy_
2. Wczytanie położeń (`Tf`) obiektów - _table_, _cabinet_
3. Inicjalizacja _Velmy_
4. Inicjalizacja planera
5. Przełączenie w tryb `jnt_imp`
6. Ustawienie palców prawego chwytaka w "hak" - ułożenie odpowiednie do zahaczenia rączki szafki

7. Zamknięcie palców lewego chwytaka - łatwiejsze planowanie ścieżki

8. Wyliczenie kata o jaki obrócić ma się baza - na podstawie `Tf` _table_
9. Zaplanowanie i wykonanie ścieżki do położenia początkowego
10. Przełączenie do trybu `cart_imp` i ustawienie niższej sztywności w osiach X i Y nadgarstka.
11. Ustawienie nadgarstka pod odpowiednim kątem względem szafki
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-40-06.png?raw=true)
12. Ruch nadgarstka do punktu wewnątrz szafki - zatrzymanie po osiągnięciu ustalonej siły nacisku na drzwiczki.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-40-34.png?raw=true)
13. Ruch nadgarstka do punktu wewnątrz szafki na lewo od uchwytu drzwiczek - zatrzymanie po osiągnięciu ustalonej siły nacisku na uchwyt.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-40-58.png?raw=true)
14. Ruch nadgarstka do trzech kolejnych punktów - otwarcie drzwiczek.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-41-10.png?raw=true)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-41-29.png?raw=true)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-48-28.png?raw=true)
15. Nieznaczne domknięcie palców prawego chwytaka - umożliwia wysunięcie chwytaka z uchwytu drzwiczek.
16. Wysunięcie chwytaka z uchwytu.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-49-01.png?raw=true)
17. Przełączenie w tryb `jnt_imp`.
18. Zaplanowanie i wykonanie ścieżki do położenia początkowego
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Screenshot_2019-12-19_09-49-39.png?raw=true)

### Algorytm wykonywania ruchu nadgarstka - przerwanie w momencie przekroczenia ustalonej siły
Ruch nadgarstka wykonywany jest przy użyciu funkcji bibliotecznej `moveCartImpRight`. Ustawiany jest parametr `path_tol`. W momencie przekroczenia wartości siły wyznaczanej jako iloczyn sztywności i `path_tol`, będącego maksymalną dopuszczalną odległością, jaką mogą pokonać wirtualne sprężyny w stawach, wyżej wymieniona funkcja zgłasza błąd `PATH_TOLERANCE_VIOLATED`. Błąd ten powoduje przerwanie ruchu - oznacza to, że chwytak naciska już odpowiednio na powierzchnię szafki lub uchwytu. Jego obsługa sprowadza się do zmiany trybu na `jnt_imp`, a następnie spowrotem na `cart_imp', dzięki czemu chwytak pozostaje w miejscu przerwania ruchu, jednak przestaje naciskać na powierzchnię.

## Trudności napotkane podczas realizacji projektu:

Zdecydowanie największą trudnością na jaką napotkaliśmy była próba otwierania drzwi szafki przy użyciu lewej ręki. Nie byliśmy świadomi, że lewy chwytak _Velmy_ modelowany jest w inny sposób niż chwytak prawy. Lewy chwytak "przyklejał się" do drzwiczek i do uchwytu. Brak poślizgu powodował "wyłamywanie" palcy, nadgarstka nawet przy dość niewielkich ruchach. Po przepisaniu funkcji na prawą rękę przy tych samych parametrach robot zachowywał się już zgodnie z oczekiwaniami - przy otwieraniu (ciągnięciu za uchwyt) chwytak ślizgał się po powierzchni uchwytu - wartości działających sił nie były przekraczane.

Podjęto również próbę wyznaczania trajektorii ruchu chwytaka w czasie otwierania drzwiczek jako fragmentu okręgu. Okazało się jednak, że bardziej efektywny jest dobór dwóch lub trzech punktów (względem układu współrzędnych szafki) metodą prób i błędów.
