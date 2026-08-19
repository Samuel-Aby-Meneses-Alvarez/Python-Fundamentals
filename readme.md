Guía Introductoria de Python

Descripción

Este documento resume las actividades realizadas durante la guía introductoria de Python. Se trabajaron conceptos básicos de sintaxis, funciones, cadenas, variables, operadores, expresiones y conversiones.

1. print() y cadenas

Se aprendió a utilizar la función print() para mostrar información en consola.

Ejemplo:

print("Hola Python")

También se practicó el uso de \n para realizar saltos de línea dentro de una misma cadena:

print("Hola\nPython")

Se trabajó con caracteres de escape como \" para mostrar comillas dentro de una cadena:

print("\"Estoy\"\"\"aprendiendo\"\"\"\"\"Python\"\"\"")

Resultado:

"Estoy"""aprendiendo"""""Python"""

2. Comentarios

Los comentarios permiten documentar el código y no son ejecutados por Python.

# Este es un comentario
print("Hola")

Durante los ejercicios se utilizaron comentarios breves para explicar operaciones y resultados.

3. Errores de sintaxis y nombres

Se experimentó eliminando comillas y paréntesis para observar los errores producidos por Python.

Por ejemplo:

# print("Hola)

puede producir un SyntaxError porque la cadena no fue cerrada correctamente.

También se comprobó que Python diferencia mayúsculas y minúsculas:

print("Hola")
# Print("Hola")  # NameError

print y Print son nombres diferentes.

4. Comillas simples y dobles

Python permite utilizar comillas dobles y simples para representar cadenas:

print("Hola")
print('Hola')

Ambas instrucciones son válidas y producen el mismo texto.

5. Operadores y expresiones

Se practicó el orden de prioridad de las operaciones matemáticas.

Orden básico:

() Paréntesis

** Potencia

*, /, //, %

+, -

Ejemplo:

print(5 + 3 * 2)

Resultado:

11

La multiplicación se realiza antes que la suma.

También se practicaron expresiones como:

print((7 + 3) * 2 - 5)
print(5 * 2 ** 3)
print(10 % 3 + 2 * 5)

6. Variables

Se aprendió a crear variables mediante el operador de asignación =.

Ejemplo:

john = 3
mary = 5
adam = 6

Después se pueden utilizar las variables en operaciones:

total_apples = john + mary + adam
print(total_apples)

Resultado:

14

También se practicó mostrar texto junto con variables:

print("Número total de manzanas:", total_apples)

7. Operadores aritméticos

Se practicaron diferentes operadores:

+     Suma
-     Resta
*     Multiplicación
/     División
//    División entera
%     Módulo
**    Potencia

Ejemplo:

total = 14

print(total + 2)
print(total - 2)
print(total * 2)
print(total / 2)
print(total // 3)
print(total % 3)
print(total ** 2)

8. Conversión de unidades

Se desarrolló un convertidor de millas y kilómetros utilizando la equivalencia:

1 milla ≈ 1.61 kilómetros

Código:

kilometers = 12.25
miles = 7.38

miles_to_kilometers = miles * 1.61
kilometers_to_miles = kilometers / 1.61

print(miles, "millas son", round(miles_to_kilometers, 2), "kilómetros")
print(kilometers, "kilómetros son", round(kilometers_to_miles, 2), "millas")

Salida:

7.38 millas son 11.88 kilómetros
12.25 kilómetros son 7.61 millas

Se aprendió que round() permite redondear un resultado:

round(resultado, 2)

El segundo argumento indica la cantidad de decimales.

9. Funciones y argumentos

Se observó que una función puede recibir diferentes argumentos.

Ejemplo:

print("Número total:", total_apples)

Aquí print() recibe más de un argumento.

También se utilizó una función dentro de otra:

print(round(11.8758, 2))

Primero se ejecuta round() y después print() muestra el resultado.

10. Expresiones algebraicas en Python

Se desarrolló una expresión matemática:

3x³ - 2x² + 3x - 1

En Python, la multiplicación debe escribirse explícitamente y las potencias utilizan **.

Código completo:

# Dato de prueba
x = 0
x = float(x)

# Evalúa la expresión
y = 3 * x ** 3 - 2 * x ** 2 + 3 * x - 1

print("y =", y)

Resultado:

y = -1.0

También se probaron los valores:

x = 1

Resultado:

y = 3.0

Y:

x = -1

Resultado:

y = -9.0

Ejercicio final: expresión algebraica completa

A continuación se deja una versión completa con los tres datos de prueba solicitados:

# Prueba 1
x = 0
x = float(x)
y = 3 * x ** 3 - 2 * x ** 2 + 3 * x - 1
print("x =", x, "| y =", y)

# Prueba 2
x = 1
x = float(x)
y = 3 * x ** 3 - 2 * x ** 2 + 3 * x - 1
print("x =", x, "| y =", y)

# Prueba 3
x = -1
x = float(x)
y = 3 * x ** 3 - 2 * x ** 2 + 3 * x - 1
print("x =", x, "| y =", y)

Salida:

x = 0.0 | y = -1.0
x = 1.0 | y = 3.0
x = -1.0 | y = -9.0

¿Qué se aprendió?

Durante la guía se adquirieron fundamentos importantes para comenzar a programar en Python:

Uso de print().

Uso de comentarios.

Creación y utilización de variables.

Cadenas de texto.

Comillas simples y dobles.

Caracteres de escape como \n y \".

Operadores aritméticos.

Prioridad de operadores.

Potencias mediante **.

División normal /.

División entera //.

Módulo %.

Uso de round().

Conversión de datos mediante float().

Uso de múltiples argumentos en print().

Identificación de SyntaxError y NameError.

Sensibilidad de Python a mayúsculas y minúsculas.

Representación de expresiones matemáticas mediante código.

Conclusión

La guía permitió comprender los elementos fundamentales de Python antes de avanzar hacia temas más complejos. Los ejercicios se desarrollaron de manera progresiva: primero se trabajó la salida por consola y las cadenas, posteriormente las variables y operaciones aritméticas, y finalmente se aplicaron estos conceptos en conversiones y expresiones algebraicas.

El punto principal aprendido es que Python requiere una sintaxis precisa. Los operadores, paréntesis, comillas, nombres de funciones y tipos de datos deben utilizarse correctamente para que el programa pueda ejecutarse.

Estos fundamentos sirven como base para continuar con estructuras de control, funciones, colecciones, programación orientada a objetos y posteriormente el desarrollo de aplicaciones.