

# Codificación usando Python
### Los motores se deben importar y declarar en primera instancia, para ello debemos saber como vamos a trabajar con estos, pudiendo usarse de manera individual o de a pares.

- ## Individual
### Importación
Para usar un Motor debemos agregar la siguiente linea de codigo al principio del proyecto. Es para poder usar los puertos y las funciones del motor.
> 
`from hub import port` 
> 
`import motor`
>
### Funciones
Existen muchas funciones que pueden hacer los motores de spike, siempre usando la clase `motor.` para poder usarlas y si pide un puerto se debe usar `port.A` o sus variantes B,C,D,E,F:
- ### Posicion Absoluta
> 
Obtiene la posicion absoluta del motor
> 
`absolute_position(port: int) -> int`
> 
- ### Pwm actual
> 
Obtiene el pwm del motor
> 
`get_duty_cycle(port: int) -> int`
> 
- ### Posicion Relativa
> 
Obtiene la posicion relativa del motor
> 
`relative_position(port: int) -> int`
> 
- ### Reset de la Posicion Relativa
> 
Cambia la posicion usada como offset cuando usas la funcion `run_to_relative_position`
> 
`reset_relative_position(port: int, position: int) -> None`
> 
- ### Fijar Velocidad
> 
Pones el motor a una velocidad constante
>
`run(port: int, velocity: int, *, acceleration: int = 1000) -> None`
>  
Codigo de ejemplo:
> 

```
from hub import port
import motor, time

# Start motor 
motor.run(port.A, 1000)
```
- ### Girar determinados Grados
> 
Gira el motor a un especifico numero de grados
> 
`run_for_degrees(port: int, degrees: int, velocity: int, *, stop: int = BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
> 
 Mientras se espera devuelve un estado de movimiento que corresponde a uno de las siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
> 
`motor.CANCELED`
> 
`motor.ERROR`
> 
`motor.DISCONNECTED`
> 
- ### Girar por tiempo
> 
Hace girar el motor por una cantidad limitada de tiempo
> 
`run_for_time(port: int, duration: int, velocity: int, *, stop: int = BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
> 
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>
- ### Gira a una posicion absoluta
>
Hace girar el motor a una determinada posicion absoluta
>
`run_to_absolute_position(port: int, position: int, velocity: int, *, direction: int = motor.SHORTEST_PATH, stop: int = BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>
- ### Gira a una posicion relativa
>
Gira un motor a una posicion relativa de la posicion actual
>
`run_to_relative_position(port: int, position: int, velocity: int, *, stop: int = BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>
- ### Fijar Pwm
>
Podemos fijar el pwm del motor
>
`set_duty_cycle(port: int, pwm: int) -> None`
>
- ### Parar un Motor
>
Podemos frenar un motor por completo
>
`stop(port: int, *, stop: int = BRAKE) -> None`
>
### Codigo de ejemplo:
>
```
from hub import port
import motor, time

# Start motor 
motor.run(port.A, 1000)

# Wait for 2 seconds 
time.sleep_ms(2000)

# Stop motor 
motor.stop(port.A)
```
>
- ### Obtener velocidad
>
Obtenemos la velocidad (grados/segundos) del motor
>
`velocity(port: int) -> int`
>

- ## Pareja de Motor
### Importación
Para usar una Pareja de Motor debemos agregar las siguientes lineas de codigos al principio del proyecto. Es para poder usar los puertos y las funciones de una Pareja de Motor.
> 
`from hub import port` 
> 
`import motor_pair`
>
### Funciones
>
Existen muchas funciones que pueden hacer las parejas de motores de spike, siempre usando la clase `motor_pair.` para poder usarlas y si pide puertos se deben usar dos `port.A, port.D` o sus variantes B-E,C-F:
>
- ### Fijar Velocidad
>
Mueve una Pareja de Motor a una velocidad constante hasta que tenga un nuevo comando dado
>
`move(pair: int, steering: int, *, velocity: int = 360, acceleration: int = 1000) -> None`
>
### Codigo de ejemplo:
>
```
from hub import port
import runloop
import motor_pair

async def main():
    # Pair motors on port A and B 
    motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

    await runloop.sleep_ms(2000)

    # Move straight at default velocity 
    motor_pair.move(motor_pair.PAIR_1, 0)

    await runloop.sleep_ms(2000)

    # Move straight at a specific velocity 
    motor_pair.move(motor_pair.PAIR_1, 0, velocity=280)

    await runloop.sleep_ms(2000)

    # Move straight at a specific velocity and acceleration 
    motor_pair.move(motor_pair.PAIR_1, 0, velocity=280, acceleration=100)

runloop.run(main())

```
- ### Girar grados
>
Mueve la Pareja de Motor a una velocidad constante mientras no llegue a su destino
>
`move_for_degrees(pair: int, degrees: int, steering: int, *, velocity: int = 360, stop: int = motor.BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>

- ### Girar por tiempo
>
Mueve la Pareja de Motor a una velocidad constante mientras no cumpla el tiempo debido
>
`move_for_time(pair: int, duration: int, steering: int, *, velocity: int = 360, stop: int = motor.BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>

- ### Mover tanque
>
Produce un movimiento en tanque de la pareja de motor a una velocidad constante hasta que se de un nuevo comando
>
`move_tank(pair: int, left_velocity: int, right_velocity: int, *, acceleration: int = 1000) -> None`
>
```
from hub import port
import runloop
import motor_pair

async def main():
    # Pair motors on port A and B 
    motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

    # Move straight at default velocity 
    motor_pair.move_tank(motor_pair.PAIR_1, 1000, 1000)

    await runloop.sleep_ms(2000)

    # Turn right 
    motor_pair.move_tank(motor_pair.PAIR_1, 0, 1000)

    await runloop.sleep_ms(2000)

    # Perform tank turn 
    motor_pair.move_tank(motor_pair.PAIR_1, 1000, -1000)

runloop.run(main())

```
>


- ### Mover tanque por grados
>
Produce un movimiento en tanque de la pareja de motor a una velocidad constante por una determinada cantidad de grados
>
`move_tank_for_degrees(pair: int, degrees: int, left_velocity: int, right_velocity: int, *, stop: int = motor.BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
```
from hub import port
import runloop
import motor_pair

async def main():
    # Pair motors on port A and B 
    motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

    # Move straight at default velocity for 360 degrees 
    await motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 360, 1000, 1000)

    # Turn right for 180 degrees 
    await motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 180, 0, 1000)

    # Perform tank turn for 720 degrees 
    await motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 720, 1000, -1000)

runloop.run(main())

```
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>


- ### Mover tanque por tiempo
>
Produce un movimiento en tanque de la pareja de motor a una velocidad constante por una determinada cantidad de tiempo
>
`move_tank_for_time(pair: int, duration: int, left_velocity: int, right_velocity: int, *, stop: int = motor.BRAKE, acceleration: int = 1000, deceleration: int = 1000) -> Awaitable`
>
```
from hub import port
import runloop
import motor_pair

async def main():
    # Pair motors on port A and B 
    motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

    # Move straight at default velocity for 1 second 
    await motor_pair.move_tank_for_time(motor_pair.PAIR_1, 1000, 1000, 1000)

    # Turn right for 3 seconds 
    await motor_pair.move_tank_for_time(motor_pair.PAIR_1, 0, 1000, 3000)

    # Perform tank turn for 2 seconds 
    await motor_pair.move_tank_for_time(motor_pair.PAIR_1, 1000, -1000, 2000)

runloop.run(main())

```
>
Mientras esperas devuelve un estado de movimiento que corresponde a uno de los siguientes constantes:
> 
`motor.READY`
> 
`motor.RUNNING`
> 
`motor.STALLED`
>
`motor.CANCELED`
>
`motor.ERROR`
>
`motor.DISCONNECTED`
>

- ### Emparejar Motores
>
Empareja dos motores (`motor_izquierdo` y `motor_derecho`) y guarda la pareja de motor en `pair`. Utilice `pair` en todas las llamadas a funciones posteriores relacionadas con `motor_pair`
>
### Codigo de ejemplo:
>
```
import motor_pair
from hub import port

motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)
```
>

- ### Parar Motores
>
Frena una pareja de motor
>
`stop(pair: int, *, stop: int = motor.BRAKE) -> None`
>
### Codigo de ejemplo:
>
```
import motor_pair

motor_pair.stop(motor_pair.PAIR_1)
```
>

- ### Separar Motores
>
Se puede separar la pareja de motor
>
`unpair(pair: int) -> None`
>
### Codigo de ejemplo:
>
```
import motor_pair

motor_pair.unpair(motor_pair.PAIR_1)
```
>






