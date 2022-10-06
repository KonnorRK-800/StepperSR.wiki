# Wiki de la librería StepperSR
Aquí explicare el funcionamiento de la librería StepperSR

## Inicialización (uso de la función InitSR()):

En primer lugar hay que inicializar el registro de desplazamiento, es decir, indicar en que pines estará conectado, y cuantos estarán concatenados en cascada. Para eso usamos la función **InitSR(int datos,int reloj, int enable, int registros)**. Donde en los parámetros van declarados los pines de datos, reloj, entable y la cantidad de registros concatenados en cascada.

## Constructores:
Luego de inicializar los registros de desplazamiento, hay que crear la instancia de ejecucion del motor paso a paso, se pueden usar varios constructores:
### StepperSR NombreInstancia(int NpasosVuelta, int Pin1, int Pin2, int Pin3, int Pin4);
Donde los parámetros "Pin1" hasta el "Pin4" indica los pines del registro de desplazamiento en el que esta conectado el motor paso a paso, y el parámetro NpasosVuelta indica la cantidad de pasos necesarios para que el motor dé una vuelta. 
### StepperSR NombreInstancia(int NpasosVuelta, int Pin1, int Pin2);
Este constructor cumple la misma función que el anterior, solo que solo utilizando 2 cables de control.
## Métodos:
Cabe mencionar que los métodos y constructores son casi (Solo le puse mayúscula en la primera letra de los métodos) iguales a la librería Stepper de Arduino, para que sea mucho mas fácil de implementar con códigos que se hayan escrito para esa librería.
Lo único que habría que hacer para adaptar el codigo:
1. Sustituir la librería original "Stepper.h" por la nueva, "StepperSR.h" en el programa.
2. Añadir la función InitSR() con sus parámetros en el bloque "Void Setup" del sketch.
3. Cambiar los constructores de "Stepper" a "StepperSR"
4. Y por ultimo, colocar en mayúsculas la primera letra de los métodos. Es decir "step" pasa a ser "Step" y "setSpeed" pasa a ser "SetSpeed".

### NombreInstancia.Step(int Pasos)
Este método hace girar el motor la cantidad de pasos que le coloques como parámetro. Si la cantidad es positiva, girara en sentido horario, si es negativa, girara en sentido antihorario. Cabe aclarar que este método no tiene rampa de aceleración/desaceleración, por lo que la correcta elección
  de velocidad con "SetSpeed" debe ser determinada con cuidado.
### NombreInstancia.SetSpeed(float RPM)
Este método se usa para seleccionar la velocidad angular de rotación del motor en RPMs. Donde el parámetro es la velocidad a la que queremos que gire el motor.
Cabe aclarar, que si no determinas la velocidad de rotación del motor, quedara por defecto un tiempo de 41666 uS entre pasos, independientemente de los pasos por RPM que tenga el motor. El porque de ese valor tan especifico... Ni yo recuerdo porque elegí ese valor.

## Circuitos y sketches de prueba:
### Vuelta y vuelta
Circuito de prueba:

![imagen](https://user-images.githubusercontent.com/97763316/178164813-a579b638-2205-40a4-ab3c-083bc7368372.png)

Este ejemplo consiste en hacer girar una vuelta en sentido horario un motor, y luego una vuelta en sentido antihorario. Esto se hará de forma secuencial con los 4 motores.
Este ejemplo sirve para hacer una demostración de como se debe usar la librería, a demás de que el circuito muestra como se pueden concatenar en cascada los registros para controlar mas motores.
### Vuelta y vuelta-2Cables
Circuito de prueba:

![steeper 2 cables](https://user-images.githubusercontent.com/97763316/194196553-41f3bc66-bb4a-44f9-b7bf-2eac09062567.png)

Como se puede apreciar, con esta forma se puede ahorrar aun mas en cableado de datos, pudiendo usar 1 solo registro de desplazamiento para manipular la misma cantidad de motores, pero por contra debes añadir mas componentes externos haciendo ligeramente mas complejo el circuito.
## Notas finales
La librería esta limitada para concatenar en cascada solo 8 registros de desplazamiento por cuestiones de velocidad. También planeo añadir mas constructores para diferente cantidad de pines, o incluso para que soporte uso de drivers Pololu.

También es posible usar instancias de distintas cantidades de pines sobre una misma serie de registros de desplazamiento. Por ejemplo una instancia de 4 pines y 2 instancias de 2 pines, todo operando sobre el mismo registro de desplazamiento.
