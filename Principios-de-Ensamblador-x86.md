# Principios de ensamblador
## Prefacio
Desde los inicios de la informática, el lenguaje ensamblador ha sido necesario para comunicarse con la computadora. Podríamos definirlo como una versión de código máquina legible por un humano. Muchos consideran ensamblador como algo muy antiguo y obsoleto, pero no es así. Tener conocimientos en ensamblador sigue siendo necesario, ya sea para realizar ingeniería inversa o para optimizar proyectos. Y muchos microprocesadores a día de hoy se siguen programando con ensamblador.

Éste documento está dirigido a desarrolladores que desean entender más a profundidad el funcionamiento de una computadora o de una Unidad de Procesamiento Central. El objetivo del libro es ayudar al lector a deshacerse de ese temor que puede llegar a ocasionar el lenguaje ensamblador, pues puede considerarse que tener conocimientos en en ensamblador es algo fundamental para ser un buen programador. 

El documento nace de la limitada cantidad de recursos que existen para aprender cualquier lenguaje ensamblador (en comparación con otros lenguajes).

Se espera del lector que tenga conocimientos básicos en programación, pues ensamblador es un lenguaje difícil y puede ser necesario hacer referencias a otros lenguajes para que el lector pueda entender los conceptos que se mencionen. Además que es necesario conocer algunos términos.

Se abarcará compuertas lógicas, la arquitectura de computadoras, y el funcionamiento del CPU, para posteriormente realizar 6 simples programas en ensamblador x86.

El documento se encuentra bajo dominio público, ya que el autor considera que el conocimiento debe ser libre y disponible para todos. Éste libro, así como el código usado se encuentran publicados igualmente de manera pública bajo licencia [unlicensed](https://github.com/Kuvrot/Principles-of-Assembly-x86?tab=Unlicense-1-ov-file).

El término "dominio público" se refiere a la condición en la que una obra, ya sea literaria, artística, musical o técnica, carece de derechos de autor y está disponible para su uso sin restricciones. En el caso de este libro y el código utilizado en él, el autor ha optado por colocarlos en dominio público.

Esto significa que cualquier persona tiene el derecho de acceder, utilizar, modificar y distribuir el contenido de este libro y su código fuente de forma totalmente libre y sin restricciones legales. El autor sostiene la convicción de que el conocimiento debe ser accesible para todos, y el dominio público promueve la colaboración y el avance en el campo de la programación y la informática.

Al liberar el contenido bajo dominio público, se busca fomentar un ambiente de aprendizaje abierto y colaborativo, donde los lectores puedan aprovechar plenamente el material sin preocuparse por cuestiones de derechos de autor.

## Arquitectura de la computadora y CPU

### Introducción
Se hablará un poco sobre la arquitectura de una computadora, y del CPU y su funcionamiento, pero se evitará adentrarse demasiado, pues se presume que el lector ya conoce una o dos cosas sobre este tema.

###  Arquitectura y el CPU
Para demostrar el funcionamiento de una computadora, debemos hablar de arquitecturas.
Para esto vamos a usar la arquitectura mas popular en computadoras, que es la arquitectura Von Neumann.

![von neumann](https://github.com/Kuvrot/Principles-of-Assembly-x86/assets/23508114/548fa2ff-c57c-4fd9-9857-a33180fa2ca1)


 - CU (Unidad de control): gestiona y controla la computadora.
 - ALU (Unidad Aritmética lógica): Se encarga del procesamiento de datos realizando operaciones aritméticas (suma, resta, multiplicación, división) o lógicas (AND , OR, NOT, etcétera.).

La memoria se encarga de almacenar datos e instrucciones para posteriormente ejecutarlas, siendo gestionada por la **Unidad de Control** y dirigida por un contador llamado **Program counter**, para que después la **Unidad Aritmética Lógica** ejecute las instrucciones. 

En la arquitectura Von Neumann la misma memoria es usada para almacenar datos e instrucciones, mientras que en otras arquitecturas como la arquitectura Harvard, los datos y las instrucciones cuentan con memorias propias. 
  
### Arquitectura x86
Actualmente y desde hace muchos años existen dos arquitecturas principales, **x86** y **ARM**, ambas funcionan para diferentes diseños de CPU. **x86** Es una arquitectura de **CPU** basada en el diseño **CISC** (Complex Instruction Set Computing), mientras que los procesadores **ARM** siguen un diseño **RISC** (Reduced Instruction Set Computing).

Explicado de manera simple CISC utiliza instrucciones complejas, con la ventaja de tener que escribir menos código, mientras que RISC utiliza instrucciones mas simples, lo que aumenta la eficiencia energética, con la consecuencia de requerir mas código.

Para las computadoras de escritorio y portátiles, los procesadores mas populares son de arquitectura x86, mientras que los procesadores con arquitectura ARM son mas utilizados en dispositivo móviles, debido a su eficiencia energética.


### Registros
De manera popular, se sabe que los computadores cuentan con muchas memorias, siendo estos la memoria principal y la memoria secundaria. En donde la memoria principal contempla la **RAM ** y la **Caché**, pero existe una memoria mucho más rápida dentro del procesador que son los **registros**, que son memorias integradas en el procesador y que son sumamente rápidas. Estas memorias se encargan de guardar un dato a la vez, por lo que si observamos como funcionan, podremos observar que básicamente están hechas de **flip-flops**.


Existen varios tipos de registros, pero los más importantes y que mas se van a usar son los **Registros de Propósito General** (GPR), que son registros que tenemos disponibles para almacenar información, y que cuentan con diferentes capacidades. Si los registros con más capacidad de tu **CPU** son de 64 bits, entonces se considera que tu sistema es de 64 bits,  por eso es que hay sistemas de 32 y 64 bits.

Los registros que mas vamos a utilizar aquí son los siguientes: `EAX , EBX , ECX , EDX`. Éstos registros son de propósito general y cuentan con una capacidad de 32 bits. 

## Lógica de ensamblador
### Sintaxis
x86 cuenta con dos sintaxis:
* Intel
* AT&T

Ambas son bastante usadas, y mas adelante veremos un poco la diferencia entre ellas, pero todos los programas que se trabajarán aquí serán hechos con la sintaxis **Intel**. Debido a que es la mas simple y es la que se trabaja con **NASM**.

No obstante es muy recomendable aprender la sintaxis **AT&T** de igual manera, pues es la que se usa al momento de programar ensamblador en C y C++.

La sintaxis básica sería la siguiente:
```[instrucción] [operando1] , [operando2] ```

### Instrucciones
Existen varias instrucciones para ensamblador como: `mov, add, sub, mul, div`, las cuales nos permiten indicarle al **CPU** lo que queremos hacer. Dichas instrucciones cuentan con un código de operación en binario para que pueda ser entendida por el **CPU**, y estos códigos de operación son asignados por el fabricante del procesador, por lo que pueden variar dependiendo del procesador y del fabricante.

Es decir, que podríamos imaginar que el procesador cuenta con una tabla interna que se vería similar a esto: 

*Tabla con valores de ejemplo*
| operación | código de operación  |
|--|--|
| add | 00 |
| sub | 01 |
| mov | 10 |
| ... | ... |

### Ejemplo 
Suponga que se tiene un CPU de un registro de 32 bits llamado ACC, y que tenemos dos números que queremos sumar denotados por n1 y n2.

Primero se mueve el valor n1 al registro ACC
` mover acc , n1 `
Ahora ACC está almacenando n1, y procederá la adición de n2
`sumar acc , n2` 
Por lo que el valor del registro ACC ahora es igual a la adición de n1 y n2

### Tipos de datos
-   byte: 8 bits  
-   word: 16 bits
-   dword: 32 bits
-   qword: 64 bits (incluye dobles de punto flotante)
-   tword: 80 bits (incluye dobles extendidos de punto flotante)
-   oword: 128 bits

## NASM
NASM (Netwide Assembler) es un ensamblador libre para la plataforma Intel x86, donde se desarrollarán los programas.
### Instalación
- Ubuntu: ``` sudo apt-get -y install nasm ```

### Iniciar el programa

 - Ubuntu
	* Suponiendo que el nombre del nuestro archivo es «programa.asm»
 ``` nasm -f elf_32 -o programa.o programa.asm ```
    * Crear el ejecutable se escribe:
 ``` ld -m elf_i386 -o programa programa.o```
   * Ejecutar el programa
   ```./programa```
 
 


## Ejercicios
### Ejercicio 1: Hola mundo
En este ejercicio el objetivo es simplemente imprimir «Hola mundo» en pantalla.

En la sección de datos definimos los datos que se usarán en el programa

```c
section .data
```
Esta sección se puede poner al inicio o al final de nuestro programa, pero aquí se pondrá al principio para que sea lo más similar a la programación con lenguajes de alto nivel.

El primer dato es una cadena de tipo db (define byte), con valor "Hello world!", llamado msg. 

El siguiente dato llamado len será igual al tamaño de msg, porque se requerirá mas adelante. 

```c
section .data
    msg db "Hello world!" , 0xa
    len equ $- msg```
```
`, 0xa` es igual a 10 en decimal, y se traduce a `\n` en **ASCII**.
 
A continuación se señala "_start" como punto de inicio.
```c
section .text
    global _start:
```

_start puede verse como la función main en C o C++.

Para imprimir una cadena en pantalla primero debemos configurar los registros. Se usarán los registros `EAX , EBX, ECX, y EDX` que son registros de propósito general de 32 bits.

El registros tendrán los siguientes valores:
* eax = 4
* ebx = 1
* ecx = msg (la cadena)
* edx = len (la longitud de la cadena)  

Los registros deben de configurar de la siguiente manera debido a que una vez estén configurados los registros haremos una interrupción (`int 0x80`) que hará una llamada al sistema (syscalls).

Si se revisa la tabla de **syscalls** para sistemas de 32 bits verá lo siguiente:
| NR |syscall name  |
|--|--|
| 0 | restart_syscall |
| 1 | exit |
| 2 | fork |
| 3 | read|
| 4 | write |
| ... | ... |

El número 4 hace referencia a escribir, por ese motivo lo asignamos al registro **eax**.

El syscall write, nos pide argumentos, los cuales se encuentran en el resto de registros: 

- **ebx** indica dónde se quiere escribir, el número 1 indica que se quiere escribir en la pantalla.
- **ecx** tendrá la cadena que queremos imprimir
- **edx** tendrá el tamaño de la cadena que se quiere imprimir.

```c 
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
``` 

Los registros ya están configurados, pero aún no se le dice al sistema que hacer con ellos. Es como si se tuvieran las siguientes variables en C:

``` int eax = 4, int ebx = 1 , int ecx = msg ,int edx = len ```

Las variables ya están asignadas, pero no se ha hecho nada con ellas.

Para esto haremos haremos la llamada al sistema con `int 0x80` para sistemas de 32 bits, y `syscall` para sistemas de 64 bits, quedando de la siguiente manera:

```c
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
    int 0x80
``` 

Esto escribirá nuestra cadena en pantalla.

Ésto podríamos compararlo con lenguajes de mas alto nivel como C.
```c
printf(1 , msg , len);
``` 
donde **eax** equivaldría a `printf()` , y donde los demás registros serían sus argumentos.   

Para finalizar nuestro programa debemos indicarle al sistema que queremos salir.

Observe de nuevo la tabla de **syscalls**
| NR |syscall name  |
|--|--|
| 0 | restart_syscall |
| 1 | exit |

Nótese que el número 1 indica salir.
Posteriormente hay que limpiar el registro **ebx** , volviéndolo 0.
```c
mov eax , 0x1
xor ebx , ebx
```
Nótese que se está usando `xor ebx , ebx` , y no `mov ebx , 0x0`. Si se analiza la tabla de verdad de **XOR**, se ve que si ambas entradas son iguales retorna 0. 

| A | B |Output|
|--|--|--|
| 0 | 0 |0|
| 0 | 1 |1|
| 1 | 0 |1|
| 1 | 1 |0|

Usar `mov ebx , 0x0` es correcto, e igual de válido, pero para una computadora es más rápido ejecutar una compuerta **XOR** que la instrucción `mov` .

Ahora se tiene la misma situación que se señaló anteriormente, en donde ya se tienen los registros configurados, pero no le ha dicho al sistema que hacer con los registros. Por lo que haremos una interrupción para hacer la llamada al sistema. Quedando así:
```c
mov eax , 0x1
xor ebx , ebx
int 0x80
```
Con ésto nuestro programa estaría terminado, quedando de la siguiente manera:
```c
section .data
    msg db "Hello world!" , 0xa
    len equ $- msg
    
section .text
    global _start:
    
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
    int 0x80
    
    mov eax , 0x1
    xor ebx , ebx
    int 0x80

```

## Ejercicio 2: Adición y sustracción de dos números
Un programa que sume y reste dos números e imprima el resultado en pantalla.
Para éste programa usaremos los números 6 y 3:
* n1 = 6
* n2 = 3

Primero se verá como sumar dos números e imprimir el resultado en pantalla.

Se inicializan los datos
```c
section .data
n1 db '6'
n2 db '3'
```
(Los datos se inicializan como carácter por cuestiones prácticas).

Se declara `_start` como el punto de inicio:
```c
section .text
	global _start
```
Movamos los datos `n1` y `n2` a los registros `eax` y `ebx` respectivamente.

```c
_start:
	mov eax , [n1]
	mov ebx , [n2]
```
Las llaves `[]`  se utilizan para indicar que queremos acceder al contenido en la dirección dada (en NASM).

Es decir que el CPU va a entender: "Mover el contenido de la dirección de memoria `n1` al registro `eax`", y lo mismo para el registro ebx.

Para saber cuando usar las llaves y cuando no, planteo la siguiente propuesta:
 * Si el dato interactúa con registros entonces entonces hay que usar llaves, de lo contrario, no. 

Para sumar n1 y n2, se deberá convertir la cadena a numero y para imprimirlo, se deberá convertir de vuelta a cadena. Para realizar esto, se hace por medio de sumar o restar '0' al dato.

Para operaciones de suma y resta se utilizan las instrucciones `add` para adición  y `sub` para sustracción.

```c
_start:
	mov eax , [n1]
	mov ebx , [n2]
	sub eax , '0'
	sub ebx , '0'
```

La razón del por que se resta un `'0'` , tiene que ver con el código ASCII. Cuando se le dice al registro `eax` que almacene `n1` y  se le reste `'0'`, el CPU resta los valores ASCII.

* 6 en código ASCII equivale a 54
* 0 en código ASCII equivale a 48

* 54 - 48 = 6

Lo mismo para la suma
Si a ese 6 se le suma '0':
6 + 48 = 54
Es decir que:
6 + 48 = '6'
porque 54 en ASCII es igual a '6'.  

Posteriormente se sumarán los dos registros y el resultado (que quedará en `eax`) se moverá de vuelta a `n1`

Pero antes de mover el valor de vuelta a `n1`, es necesario volver a convertir el contenido del registro `eax` a cadena con `add eax , '0'`. Y posteriormente se podrá mover el valor del registro `eax` a `n1`.

```c
_start:
	mov eax , [n1]
	mov ebx , [n2]
	sub eax , '0'
	sub ebx , '0'
	add eax , ebx
	add eax , '0'
	mov [n1] , eax
	
```

Para imprimir el número hacemos el mismo procedimiento que el Ejercicio 1 y terminamos el programa.

```c
section .data
    n1 db '6'
    n2 db '3'
    
section .text
    global _start:
    
_start:
    mov eax , [n1]
    mov ebx , [n2]
    sub eax , '0'
    sub ebx , '0'
    add eax , ebx
    add eax , '0'
    mov [n1] , eax
    
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , n1
    mov edx , 0x1
    int 0x80
    
    mov eax , 0x1
    xor ebx , ebx
    int 0x80
 
```

A modo de práctica, trate de realizar la resta por tu cuenta.

Ahora suponga que quiere un dato específico para el resultado de la suma, y un dato específico para la resta.

Para esto necesitamos inicializar dos datos que se llamarán `sum` para el resultado de la suma y `res` para el resultado de la resta. Pero se declararán en la sección `.data`, si no en otra sección llamada `.bss`, la cual es para declarar datos no inicializados.

```c
section .bss
    sum resb 1 
    res resb 1
```
`resb` significa «reservar byte», y el número a continuación indica cuántos bytes queremos reservar. En este caso solo se necesita uno.

Puede surgir la siguiente duda: ¿por qué no simplemente declararlas en la sección `.data` e inicializar los datos con valor 0?. La respuesta es que es posible, sin embargo hay que tomar en cuenta que al inicializar el dato, esto consume tiempo de CPU, por lo que el programa tardará más en iniciar. Es verdad que la diferencia en este caso sería mínima, pero ésto es ingeniería, y el deber de un ingeniero es resolver problemas de la manera mas eficiente posible.

Dicho esto, los datos quedarían de la siguiente manera:

```c
section .data
    n1 db '6'
    n2 db '3'

section .bss
    sum resb 1 
    res resb 1
```

Ahora se combinará el proceso de suma de números anterior, pero ahora asignando los resultados aritméticos a sus respectivos datos.

```c
_start:
    mov eax , [n1]
    mov ebx , [n2]
    sub eax , '0'
    sub ebx , '0'
    add eax , ebx
    add eax , '0'
    mov [sum] , eax
    mov eax , [n1]
    sub eax , '0'
    sub eax , ebx
    add eax , '0'
    mov [res] , eax
    
    ;Ending the program
    mov eax , 0x1
    xor ebx , ebx
    int 0x80

```
Y ahora solo queda imprimir los resultados:

```c
_start:
    mov eax , [n1]
    mov ebx , [n2]
    sub eax , '0'
    sub ebx , '0'
    add eax , ebx
    add eax , '0'
    mov [sum] , eax
    mov eax , [n1]
    sub eax , '0'
    sub eax , ebx
    add eax , '0'
    mov [res] , eax

   ;printing the addition result
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , sum
    mov edx , 0x1
    int 0x80
    
   ;printing the substraction result
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , res
    mov edx , 0x1
    int 0x80
    
    ;Ending the program
    mov eax , 0x1
    xor ebx , ebx
    int 0x80

```

Al terminar el programa se debería tener la siguiente salida:
```
93
```

Si se quiere imprimir una nueva linea para tener la siguiente salida:
```
9
3
```

Se debe inicializar un dato con valor 0xa `newline db 0xa`, esto es porque 0xa que es igual a 10, y que es igual  '/n' en ASCII

y simplemente la imprimimos después de imprimir la adición: 

```c
section .data
    n1 db '6'
    n2 db '3'
    newline db 0xa

section .bss
    sum resb 1 
    res resb 1
    
section .text
    global _start:
    
_start:
    mov eax , [n1]
    mov ebx , [n2]
    sub eax , '0'
    sub ebx , '0'
    add eax , ebx
    add eax , '0'
    mov [sum] , eax
    mov eax , [n1]
    sub eax , '0'
    sub ebx , eax
    add eax , '0'
    mov [res] , eax
    
    ;printing the addition
    
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , sum
    mov edx , 0x1
    int 0x80
    
    ;printing a new line
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , newline
    mov edx , 0x1
    int 0x80
    
    ;printing the substraction result
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , res
    mov edx , 0x1
    int 0x80
    
    mov eax , 0x1
    xor ebx , ebx
    int 0x80


```
Y deberíamos tener la siguiente salida:
```
9
3
```
Y de esta manera el programa queda terminado.






















