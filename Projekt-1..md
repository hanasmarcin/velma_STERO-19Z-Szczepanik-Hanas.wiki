# Projekt 1.
## Treść zadania:
Należy napisać program sterujący robotem _Velma_, który spowoduje, że robot chwyci słoik znajdujący się na jednym stole i przeniesie go na środek drugiego stołu.

Dodatkowe założenia:
* obiekt znajduje się w przestrzeni operacyjnej _Velmy_
* położenie obiektów (przedmiotu i stołów) otrzymywane jest z _Gazebo_
* obiekt ma zostać chwycony bez względu na jego orientację w płaszczyźnie XY

## Realizacja projektu:
### Stworzony świat:
Świat został stworzony poprzez edycję istniejącego już świata `cabinet.world`. Została z niego usunięta szafka, dodano słoik i nieznacznie zmieniono położenie stołu i półki na książki. Zapisano go pod nazwą `tables.world`. Przed rozpoczęciem pracy nad projektem stworzono mapy (korzystając ze skryptu z Laboratorium 1. cz. 2 - `lab1_2.py`) - `tables.ot` i `tables.bt`, które będą wykorzystywane przez planer.
## Stworzona mapa
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_rviz.JPG)

### Uruchomienie 
* `roscore`
* `roslaunch stero_velma velma_system_stero.launch world_name:=worlds/tables.world`
* `roslaunch velma_ros_plugin velma_planner.launch` - uruchomienie wtyczki planera
* `rosrun octomap_server octomap_server_node tables_map.ot` - wczytanie mapy
* `roslaunch stero_velma proj1_utils.launch` - publikowanie koniecznych _Tf_
* `rosrun velma_task_cs_ros_interface initialize_robot.py`
<br/> Należy odczekać aż powyższy program zostanie zrealizowany, zanim przejdzie się do kolejnego punktu.
* `rosrun stero_velma proj1.py`

Dodatkowo w celu wizualizacji w _RVIZ_:
* `rosrun rcprg_ros_utils run_rviz.sh`
### Algorytm realizowany w programie:
Algorytm w całości realizowany jest w programie napisanym w skrypcie: `proj1.py`.
1. Inicjalizacja interfejsu _Velmy_
2. Wczytanie położeń (`Tf`) obiektów - _object1 (jar)_, _table1 (table)_ i _table2 (bookshelf)_
3. Inicjalizacja _Velmy_
4. Inicjalizacja planera
5. Przełączenie w tryb `jnt_imp`
6. Zamknięcie palców lewego i prawego chwytaka - ułatwia to planowanie trajektorii przez planer
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_start.JPG)
7. Zaplanowanie i wykonanie ścieżki do pozycji startowej (podanej w formie nastaw stawów), z której możliwe jest przejście do trybu `cart_imp` i zbliżenie się chwytaka do przedmiotu bez kolizji z otoczeniem.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_traj.JPG)
8. Otwarcie chwytaka, którym ma zostać złapany przedmiot.
9. Przełączenie w tryb `cart_imp`
10. Wczytanie położenia nadgarstka (tj. układu `right_arm_7_link`).
11. Wyliczenie położenia nadgarstka, w którym może nastąpić chwyt. Wyliczenie odbywa się na podstawie położenia nadgarstka oraz słoika (tj. _object1_).
12. Ruch nadgarstka w wyznaczone położenie.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_pose.JPG)
13. Chwyt przedmiotu i podniesienie go (w trybie `cart_imp`) - powrót do pozycji startowej z pkt. 7.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_chwyt.JPG)
14. Przełączenie w tryb `jnt_imp`.
15. Zaplanowanie i wykonanie ścieżki do pozycji końcowej (podanej w formie nastaw stawów) - z której możliwe jest przejście do trybu `cart_imp` i zbliżenie się chwytaka do miejsca odłożenia przedmiotu bez kolizji z otoczeniem.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_traj2.JPG)
16. Przełączenie w tryb `cart_imp`.
17. Wczytanie położenia nadgarstka (tj. układu `right_arm_7_link`).
18. Wyliczenie położenia nadgarstka, w którym może nastąpić odłożenie przedmiotu. Wyliczenie odbywa się na podstawie położenia nadgarstka oraz położenia środka stołu (tj. _table2_).
19. Odłożenie przedmiotu - ruch nadgarstka w wyznaczone położenie i puszczenie przedmiotu chwytakiem.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Proj1_puszcz.JPG)
20. Odsunięcie chwytaka od przedmiotu do pozycji z pkt. 15.
### Algorytm wyznaczania położenia nadgarstka, z którego możliwe jest chwycenie/odłożenie przedmiotu.
Algorytm musi uwzględniać to, że układ współrzędnych związanych z przedmiotem (symetrycznym względem osi Z) może mieć różne położenie w układzie nadrzędnym - stała jest jedynie orientacja wzdłuż osi Z - puszka stoi. Może ona być obrócona albo nie znajdować się na środku stołu. Z tego powodu chwytak w trybie `cart_imp` nie może jako położenie końcowe przyjąć po prostu położenia puszki. Sytuacja wygląda analogicznie z położeniem chwytaka przed odłożeniem puszki - należy uwzględnić możliwość obrotu stołu wokół osi Z. Dodatkowo w trybie `cart_imp` można zadawać położenia nadgarstka (tj. układu `right_arm_7_link`), a nie samego chwytaka. To przesunięcie również musi zostać uwzględnione w wykorzystywanym algorytmie.

Wyznaczenie położenia chwytaka sprowadza się do wyznaczenia jego pozycji: **x, y, z** oraz orientacji: kątów **r,p,y**.
Zacznijmy od parametrów, które nie muszą być wyznaczane:
* współrzędna z ustalana jest na podstawie pozycji puszki - nadgarstek musi znajdować się o **0.1** powyżej środka puszki w osi Z, aby nie zahaczać o stół. Wartość **0.1** dobrana została eksperymentalnie.
* **kąt r** oraz **kąt p** muszą być ustawione na **0**, gdyż chcemy ściskać puszkę w osi prostopadłej do osi Z
* **kąt y** jesteśmy w stanie wyznaczyć znając odległości **a** oraz **b** (odległości wzdłóż osi X oraz Y) między pozycjami nadgarstka oraz puszki. Kąt y będzie rozwiązaniem funkcji _arctg(b/a)_ w programie użyto funkcji _atan2_, aby otrzymać wyniki z zakresu -180st; 180st.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Schemat2.PNG)


Czerwony punkt - pozycja nadgarstka, kąt alfa - szukany kąt y.
* Współrzędne końcowe nadgarstka **xk** i **yk** należy wyznaczyć w taki sposób, aby nadgarstek znajdował się na prostej łączącej początkowe położenie nadgarstka i puszki, ale oddalony o **0.23** (wartość dobrana eksperymentalnie, umożliwia chwycenie obiektu, nie dotykając go uprzednio). Należy wyznaczyć zatem korekcję **dx** oraz **dy** - o ile należy zmienić zadane współrzędne, aby były one adekwatne dla nadgarstka a nie chwytaka. Przykład wyznaczenia korekcji w osi X ilustruje poniższy układ:

![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Schemat1.PNG)


Widać zatem, że korekcję da łatwo wyznaczyć ze wzoru: **da=0.23*cos(y)**, gdzie y to wyznaczony powyżej kąt. Analogicznie dla korekcji współrzędnej **y**, **db=0.23*sin(y)**. Ostatecznie współrzędne końcowe **xk**, **yk** nadgarstka wyznaczane są ze wzorów: 
1. **xk = xp+a-da**
2. **yk = yp+b-db**<br/>
**xp, yp** - początkowe współrzędne pozycji nadgarstka<br/>
**a, b** - odległości wzdłóż osi X i Y<br/>
**da, db** - korekcje wprowadzone ze względu na niezerową odległość chwytaka od nadgarstka

Dodatkowo należy uwzględnić to, że odczytywane położenia (`Tf`) publikowane przez _Gazebo_ informują o geometrycznym środku puszki, ale w przypadku stołów współrzędna z=0, więc punkt znajduje się na podłożu pod środkiem stołu.

Funkcja wyliczająca położenie końcowe nadgarstka:
```
def calculate_tf_dest(Tf_object, correction):
    tool_tf = velma.getTf("B", "Tr")
    tool_tf.p[2] = Tf_object.p[2]
    tf_diff = PyKDL.diff(tool_tf, Tf_object, 1.0)
    alpha = math.atan2(tf_diff.vel[1], tf_diff.vel[0])
    print tf_diff.vel
    tf_diff.vel[0] -= TOOL_DIST*math.cos(alpha)
    tf_diff.vel[1] -= TOOL_DIST*math.sin(alpha)
    return PyKDL.Frame(PyKDL.Rotation.RPY(0.0, 0.0, alpha), tool_tf.p+tf_diff.vel+correction)
```
## Reakcja na błędy
* Kiedu nie uda się złapać obiektu - zatrzymuje się, kończy działanie programu i zwraca błąd.
* Kiedy nie uda się zaplanować trajektorii (`jnt_imp`) - ponawia próbę planowania 15 razy. Gdy to nie przyniesie efektu - kończy działanie programu i zwraca błąd.
## Trudności napotkane podczas realizacji projektu:
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Szczepanik-Hanas/blob/master/Przewrocony_sloik.JPG)
Robot nie zmieniał trybu pracy z `jnt_imp` na `cart_imp` - wynikało to z błędnie dobranej pozycji startowej robota - jedna z nastaw stawu była zbyt bliska wartości granicznej i zmiana trybu powodowała przejście robota do stanu idle. Problem rozwiązano, korygując pozycję startową tak, aby wartości nastaw były oddalone od wartości granicznych.

