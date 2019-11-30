# Laboratorium 1.
## Część 1. 
### Treść zadania:
Należy poruszać końcówką robota wzdłuż krawędzi okręgu. Okrąg nie może znajdować się w płaszczyźnie XY. Ruch realizowany jest w trybie `cart_imp`
### Realizacja zadania - algorytm działania:
1. Wygenerowanie współrzędnych trajektorii (40 punktów) przybliżających okrąg
2. Dokonanie rotacji trajektorii w przestrzeni (biblioteka `PyKDL`)
3. Inicjalizacja _Velmy_ w trybie `cart_imp`
4. Zadanie ścieżki jako listy współrzędnych do osiągnięcia oraz czasów trwania ruchu
5. Zakończenie działania programu
### Uruchomienie programu
W kolejnych oknach terminala należy podać wywołania:
* `roscore`
* `roslaunch stero_velma velma_system_stero.launch`
* `rosrun stero_velma lab1_1.py`
Dodatkowo w celu wizualizacji w _RVIZ_
* `rosrun rcprg_ros_utils run_rviz.sh`
* `roslaunch path_tf_vis path_tf_vis.launch frame_id:=right_arm_7_link `
### Wizualizacja symulacji w _RVIZ_
