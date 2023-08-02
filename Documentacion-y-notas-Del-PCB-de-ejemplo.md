# Documentacion y notas Del PCB de ejemplo

Cabe denotar primero que nada, que el pcb de ejemplo fue hecho con el objetivo de poder ser hecho en una 
unica capa, a demas de que las dimensiones, son las del ultimo trozo de baquelita que tenia, de ahi que 
tenga una cantidad ingente de puentes por esas dos limitaciones.

El Pcb cuenta con 2 L298 y 2 L293D como integrados de potencia, dirijido por 2 CD4094 conectados en cascada.
el conexionado es casi identico al del esquematico de ejemplo para el skkech de ejemplo "vuelta y vuelta",
las unicas diferencias son:

* Que los pines de enable de los integrados de potencia estan conectados a un pin de salida y no directamente
a 5V como en el esquematico original, esto para poder desactivar los motores sin tener que desactivar toda la
placa.

* La otra diferencia es algo mas notoria, en vez de tener 4 L293D, hay 2 L298N y 2 L293D, tambien, porque era
los integrados que tenia a la mano, pero no hay ninguna diferencia en cuanto a funcionamiento (A parte de que
los L298 soportan motores de mayor corriente).

Otra cosa que cabe resaltar, es que el L298 requiere si o si los diodos de proteccion a la salida porque no 
los tiene integrado internamente. (PONGANLOS SI APRECIAN SU DINERO Y TIEMPO)

Tambien dispuse de unos Jumpers en donde puedes conectar una resistencia y la logica analogica necesaria para
que sea posible leer la corriente que atraviesa al motor conectado al L298, si no van a medir la corriente, 
simplemente puenteen los jumers (paramas informacion, lean la hoja de datos del L298).

![image](https://github.com/KonnorRK-800/StepperSR/assets/97763316/de1604cb-5172-4bb5-9306-de53284777f4)

Usando el skech de ejemplo "vuelta y vuelta" y conectando los 4 motores, funcionaria todo perfectamente.
Pero, los integrados estan desordenados. Por eso en el archivo original los numere como N1, N2... etc. Esto
sirve para indicar cual es el orden en el que estan en la cascada.

Tambien marcare los puntos donde estan las salidas de los motores:

![image](https://github.com/KonnorRK-800/StepperSR/assets/97763316/6c3db084-ee8e-4eb6-baab-cf997198f645)

Esta no es la documentacion definitiva, por eso no es tan seria como me gustaria. Pero tengo sueño, lo arreglare luego, bye.
