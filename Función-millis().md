La función millis() es una función muy utilizada en la programación de microcontroladores, especialmente en entornos como Arduino, que permite obtener el tiempo transcurrido en milisegundos desde que el microcontrolador comenzó a ejecutar el programa.
## Características principales de millis():
1. Retorno: Devuelve un valor de tipo unsigned long (entero sin signo de 32 bits), que representa el número de milisegundos desde el inicio del programa.
2. Precisión: Tiene una resolución de 1 ms (dependiendo del reloj del microcontrolador).
3. No bloqueante: A diferencia de delay(), no detiene la ejecución del programa.
4. Desbordamiento: El contador se reinicia después de aproximadamente 49.7 días (debido al límite de 32 bits).
## Ventajas sobre delay():
<ul>
 <li>Permite realizar múltiples tareas (multitarea cooperativa).</li>
 <li>No congela el programa mientras espera.</li>
</ul>

## ¿Cómo funciona internamente?
<ul>
 <li>Usa un timer interno del microcontrolador que incrementa un contador cada milisegundo.</li>
 <li>En arduino y en pic suele utilizarse el TIMER 0.</li>
</ul>

## Función MILLIS() en microcontroladores PIC
En los microcontroladores PIC (como el 16F877A), no existe una función millis() incorporada como en Arduino, pero se puede implementar manualmente usando un Timer y una interrupción para llevar la cuenta del tiempo transcurrido en milisegundos.

## Implementación de millis() en un PIC 16F877A programado en pic C compiler
Para crear una función similar a millis(), se tiene que configurar un Timer (por ejemplo, el Timer0 o el Timer1) y una interrupción por desbordamiento para incrementar un contador global de milisegundos.
```c
uint32_t milisegundos = 0;   //Contador global de milisegundos
```

Utilizando el módulo TMR0, se crea una función el cual se encarga de la configuración del TMR0 y la habilitación de interrupciones del TMR0.
```c
void configurar_tmr0(void){
   //Configuramos el TMR0
   setup_timer_0(T0_INTERNAL|RTCC_DIV_8); //Setea el modulo TMR0 como temporizador y utiliza un prescaler de 1:8
   //Configurar la interrupción TMR0
   enable_interrupts(int_timer0); //habilita la interrupción TMR0
   enable_interrupts(global); //habilita la interrupcion GLOBAL
   set_timer0(131);           //Carga el numero 131 para la obtención de 1ms
}
```
Función o subrutina del servicio de interrupción del TMR0:
```c
//Subrutina o funcion que atiende la interrupcion por TMR0
#INT_TIMER0
void INT_TMR0(void){
   set_timer0(131);  //se carga el valor 131 para una temporización de 1ms
   milisegundos++;   //incrementa cada un milisegundo
}
```
Función millis():
```c
//Funcion millis
uint32_t millis(void){
   static uint32_t m;   //Variable local para guardar cada milisegundo
   disable_interrupts(global);   //Se desactivan las interrupciones globales
   m=milisegundos;               //Se guardan los milisegundos en la variable m
   enable_interrupts(global);    //Se activa las interrupciones globales
   return m;                     //Retorna el contenido de la variable m
}
```