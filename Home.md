# Wiki de la libreria StepperSR
aqui explicare el funcionamiento de la libreria StepperSR

## Inicializacion (uso de la funcion InitSR()):

En primer lugar hay que inicializar el registro de desplazmiento, es decir, indicar en que pines estara conectado, y cuantos estaran concatenados en cascada. Para eso usamos la funcion **InitSR(int datos,int reloj, int enable, int registros)**. Donde en los parametros van declarados los pines de datos, reloj, enable y la cantidad de registros concatenados en cascada.

## Constructores:
Luego de inicializar los registros de desplazamiento, hay que crear la instancia de ejecucion del motor paso a paso, usando el constructor:
**StepperSR NombreInstancia(int NpasosVuelta, int Pin1, int Pin2, int Pin3, int Pin4);**
Donde los parametros "Pin1" hasta el "Pin4" indica los pines del registro de desplazamiento en el que esta conectado el motor paso a paso, y el parametro NpasosVuelta indica la cantidad de pasos necesarios para que el motor dé una vuelta. 

## Métodos:
Cabe mencionar que los metodos y constructores son casi (Solo le puse mayuscula en la primera letra de los metodos) iguales a la libreria Stepper de arduino, para que sea mucho mas facil de implementar con codigos que se hayan escrito para esa libreria.
Lo unico que habria que hacer para adaptar el codigo:
1. Sustituir la libreria "Stepper.h" por la libreria "StepperSR.h" en el programa.
2. añadir la funcion InitSR() con sus parametros en el bloque "Void Setup" del sketch.
3. Cambiar los constructores de "Stepper" a "StepperSR"
4. Y por ultimo, colocar en mayusculas la primera letra de los metodos. Es decir "step" pasa a ser "Step" y "setSpeed" pasa a ser "SetSpeed".

### NombreInstancia.Step(int Pasos)
Este método hace girar el motor la cantidad de pasos que le coloques como parametro. Si la cantidad es positiva, girara en sentido horario, si es negativa, girara en sentido antihorario. Cabe aclarar que este metodo no tiene rampa de aceleracion/desaceleracion, por lo que la correcta eleccion
  de velocidad con "SetSpeed" debe ser determinada con cuidado.
### NombreInstancia.SetSpeed(float RPM)
Este metodo se usa para seleccionar la velocidad angular de rotacion del motor en RPMs. Donde el parametro es la velociad a la que queremos que gire el motor.
Cabe aclarar que si no seteas la velociad de rotacion del motor, quedara por defecto un tiempo de 41666 uS entre pasos, independientemente de los pasos por rpm que tenga el motor. El porque de ese valor tan especifico... Ni yo recuerdo porque elejí ese valor.

## Circuitos y sketches de prueba:
### Vuelta y vuelta

![imagen](https://user-images.githubusercontent.com/97763316/178164813-a579b638-2205-40a4-ab3c-083bc7368372.png)

Este ejemplo consiste en hacer girar una vuelta en sentido horario un motor, y luego una vuelta en sentido antiorario. Esto se hara de forma secuaencial con los 4 motores.
Este ejemplo sirve para hacer una demostracion de como se debe usar la libreria, a demas de que el circuito muestra como se pueden concatenar en cascada los registros para controlar mas motores.

## Notas finales
La libreria esta limitada a solo 8 registros de desplazamiento por cuestiones de velocidad. Tambien planeo añadir mas constructores para diferente cantidad de pines
