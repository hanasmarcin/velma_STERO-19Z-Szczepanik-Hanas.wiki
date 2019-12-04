# Laboratorium 1.
## Część 1. 
### Treść zadania:
Należy poruszać końcówką robota wzdłuż krawędzi okręgu. Okrąg nie może znajdować się w płaszczyźnie XY. Ruch realizowany jest w trybie `cart_imp`
### Realizacja zadania - algorytm działania:
Algorytm realizowany jest prze program w skrypcie `lab1_1.py`
1. Wygenerowanie współrzędnych trajektorii (40 punktów) przybliżających okrąg
2. Dokonanie rotacji trajektorii w przestrzeni (biblioteka `PyKDL` - mnożenie przez macierz obrotu)
3. Inicjalizacja _Velmy_ w trybie `cart_imp`
4. Zadanie ścieżki jako listy współrzędnych do osiągnięcia oraz czasów trwania ruchu
5. Zakończenie działania programu
### Uruchomienie programu
W kolejnych oknach terminala należy podać wywołania:
* `roscore`
* `roslaunch stero_velma velma_system_stero.launch`
* `rosrun velma_task_cs_ros_interface initialize_robot` - inicjalizacja silników _Velmy_
<br/> Należy odczekać aż powyższy program zostanie zrealizowany, zanim przejdzie się do kolejnego punktu.
* `rosrun stero_velma lab1_1.py`

Dodatkowo w celu wizualizacji w _RVIZ_:
* `rosrun rcprg_ros_utils run_rviz.sh`
* `roslaunch path_tf_vis path_tf_vis.launch frame_id:=right_arm_7_link ` - wyświetlanie ścieżki ruchu danego członu
### Wizualizacja symulacji w _RVIZ_
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Patk_Lab1_1.JPG)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Path_Lab1_1v2.JPG)

## Część 2.
### Treść zadania:
Wykonać ruch głową i korpusem _Velmy_ tak, aby odkryć jak największą przestrzeń wokół robota.
### Realizacja zadania - algorytm działania:
Ruch robota realizowany jest w trybie `jnt_imp`. Algorytm realizowany jest w całości w skrypcie `lab1_2`.
1. Inicjalizacja _Velmy_ w pozycji startowej - tułów w pozycji 0, głowa w pozycji 0.
2. Ruch głową do położenia środek-góra.
3. Ruch korpusu o 90st w lewo-środek.
4. Ruch głową do położenia lewo-góra.
5. Ruch głową do położenia lewo-dół.
6. Ruch głową do położenia środek-dół.
7. Ruch korpusu o 180st w prawo.
8. Ruch głowy do położenia prawo-dół.
9. Ruch głowy do położenia prawo-góra.
10. Ruch głowy do położenia środek-góra.
11. Ruch korpusu do pozycji 0.
12. Ruch głowy do położenia środek-środek.
13. Ruch korpusu o 90st w lewo.
14. Ruch głowy do położenia lewo-środek.
15. Ruch głowy do położenia środek-środek.
16. Ruch korpusu o 180st w prawo.
17. Ruch głowy do położenia prawo-środek.
18. Powrót do pozycji startowej

Po odkryciu mapy należy ją zapisać, aby mogła być później używana.
### Uruchomienie 
* `roscore`
* `roslaunch stero_velma velma_system_stero.launch`
* `rosrun velma_task_cs_ros_interface initialize_robot`
<br/> Należy odczekać aż powyższy program zostanie zrealizowany, zanim przejdzie się do kolejnego punktu.
* `roslaunch velma_common octomap_server.launch` 
* `rosrun stero_velma lab1_2.py`

Dodatkowo w celu wizualizacji w _RVIZ_:
* `rosrun rcprg_ros_utils run_rviz.sh`

Po odkryciu mapy należy ją zapisać pod unikatową nazwą w formacie `.bt` lub `.ot` uruchamiając:
* `rosrun octomap_server octomap_saver moja_mapa.ot`

Mapę można następnie wczytać na serwer map:
* `rosrun octomap_server octomap_server_node moja_mapa.ot`

### Wizualizacja symulacji w _RVIZ_:
Pozycja poczatkowa - zakryta mapa:
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Patk_Lab1_2.JPG)
Mapa w trakcie odkrywania:
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Patk_Lab1_2v2.JPG)
Mapa odkryta:
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Patk_Lab1_2v4.JPG)

### Trudności napotkane podczas wykonywania zadania:
Najwięcej czasu zajęło nam znalezienie błędu, który polegał na podawaniu argumentu 0 jako pierwszego parametru listy czasów w zadawanej trajektorii (część 1. laboratorium). Robot chciał wtedy wykonać ruch w nieskończenie krótkim czasie - ruch niedozwolony i program wyrzucał błąd.