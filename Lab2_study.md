# Estudio de Modificaciones - Laboratorio 2

Este documento explica las modificaciones y la arquitectura necesarias dentro del proyecto (Scanner, Parser y AST) para extender el compilador con la resta, división, potencia y funciones matemáticas.

## 1. Inclusión de la resta (`-`) y la división (`/`)

Para soportar operadores matemáticos binarios básicos posteriores a la suma y la multiplicación, es necesario integrarlos en tres fases importantes del compilador:

- **Análisis Léxico (Scanner)**:  
  En el archivo `scanner.cpp`, se verifica el carácter actual dentro del `switch` que evalúa los operadores. Se asociaron los tokens correspondientes `Token::MINUS` y `Token::DIV` cuando se leen los caracteres `-` y `/` de la cadena de entrada.

- **Árbol de Sintaxis Abstracta (AST)**:  
  En `ast.h` y `ast.cpp`, el enum `BinaryOp` debe contener los tipos `MINUS_OP` y `DIV_OP`. La función `binopToChar` mapea correspondientemente el operador a su representacion textual (Ej. `-` y `/`) para que sea correctamente renderizada al graficar los nodos en el archivo formato **.dot**.

- **Análisis Sintáctico (Parser)**:  
  Estos operadores tienen la misma **precedencia o prioridad** que sus contrapartes:
  - La resta (`-`) es agregada a la regla gramatical `parseP()` (la cual se encarga de suma y resta), expandiendo el ciclo evaluador a `while (match(Token::PLUS) || match(Token::MINUS))`.
  - La división (`/`) se asocia a la función `parseE()` que se encarga de términos multiplicativos, permitiendo iterar construcciones con `while (match(Token::MUL) || match(Token::DIV))`.

## 2. Reconocimiento del Operador de Potencia (`**`)

El símbolo de la potencia está posicionado como la operación matemática de mayor prioridad jerárquica luego del uso de paréntesis en este lenguaje. Esto requiere una extensión directa y puntual en las mismas tres capas:

- **Análisis Léxico (Scanner)**:  
  Cuando el escáner se topa con el carácter de estrella `*`, se evalúa obligatoriamente si el *próximo carácter* en el texto de entrada es otra estrella `*` mediante una comprobación anticipada. De ser el caso, se consumen ambas y se genera el token consolidado `Token::POW`. Caso contrario se emite el token regular de la multiplicación `Token::MUL`.
  
- **Árbol de Sintaxis Abstracta (AST)**:  
  Se incluye el identificador `POW_OP` mapeado en formato de texto estricto a `"**"` dentro del sistema y clase visual en `ast.cpp`.
  
- **Análisis Sintáctico (Parser)**:  
  Se implementó una nueva función y por consiguiente rama del árbol de evaluación abstracta `parsePow()`. Debido a que esta tiene nivel y jerarquía mayor, es procesada e instanciada antes que la multiplicación:
  - `parseE()` (nivel de multiplicación) ahora invoca internamente a `parsePow()` para derivar todos sus factores, en lugar de conectarse y saltar de forma directa al esquema y nivel inferior `parseF()`.
  - La definición gramatical jerárquica de `parsePow()` usa un modelo de recursividad pura (**Asociatividad derecha**, permitiendo el comportamiento real de `2**3**2`). En este sentido en cada iteración invoca base a `parseF()` y si cruza ante un `Token::POW`, invoca sobre sí misma a `parsePow()`, ensamblando formalmente al final de la ejecución la variable `BinaryExp`.

## 3. Soporte para Funciones Matemáticas

Para poder incluir funciones como `sqrt(x)`, `cos(x)` o escenarios con argumentos complejos o encapsuladaos, como `sin(x + 2,5)`, el enfoque reside en identificar palabras/cadenas regulares antes que un grupo encapsulado de paréntesis inicie su cálculo jerárquico.

- **Análisis Léxico (Scanner)**:  
  El código de `scanner.cpp` fue extendido añadiendo bucles y validaciones de C nativo `isalpha()` e `isalnum()` para barrer, agrupar e ingerir secuencias de caracteres alfanuméricos unificados. Estos fragmentos aglutinados son empaquetados e introducidos al sistema representándolos internamente por el `Token::ID`.
  
- **Jerarquía AST Adicional**:  
  Debido a que una invocación de función no encaja matemáticamente con la representación de una expresión binaria convencional que necesita una izquierda y una derecha, se integró la clase extra `FunctionExp` en `ast.h`, que hereda la plantilla base de `Exp`. Esta nueva figura y nodo guarda concretamente el nombre de dicha función dentro de un string de C++, y además reserva la expresión matemática compleja y entera a validar dentro un nodo de hijo único `Exp* arg`. Este hijo es enlazado de forma exclusiva en el archivo de grafos DOT.
  
- **Análisis Sintáctico (Parser - Función `parseF()`)**:  
  El método `parseF()` es en sí la capa base con mayor prioridad general en ser resuelta; y en esencia, en un inicio solo reconocía y manejaba números constantes absolutos junto al uso expresivo de paréntesis. 
  Ahora incluye un nuevo puente y condición evaluador implementado en código mediante `if (match(Token::ID))` que se activa cuando el analizador choca con ciertas estructuras léxicas denominadas o descritas mediante letras. La secuencia implementada obliga a que luego de la función (ej: *cos*) exista un `LPAREN`, la evaluación interior con una nueva llamada a un reintento gramatical jerárquico cíclico con `parseP()`, y un `RPAREN` de cierre correcto, validando formal o sintácticamente que es una función e introduciéndolo y re-enviándolo como `FunctionExp` con el nombre recolectado hacia todos los parent scopes.
