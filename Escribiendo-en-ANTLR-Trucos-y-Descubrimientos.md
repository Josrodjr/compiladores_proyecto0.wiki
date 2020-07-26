# Gramatica de ANTLR4

Luego de la instalacion y de probar que efectivamente nuestro generador funciona podemos sumergirnos un poco en la gramatica de ANTLR.
Primero les voy a resumir en cuatro lineas de codigo [omitiendo espacios] todos los ejemplos que encontraran sobre el lexer de este lenguaje.


    // Definir una gramatica llamada Hola
    grammar Hola;

    // Reglas del Parser
    // Va a ordenar en el arbol solamente: 'hola' seguido de cualquier combinacion de la 'a' a la 'z',
    hi : 'hola' ID ;

    // Tokens del Lexer
    // Todas las letras de la 'a' a la 'z'
    ID : [a-z]+ ;
    // Saltar espacios en blanco (para lenguajes en que la indentacion no es importante 'C', 'C++', 'Java', etc.)
    WS : [ \t\r\n]+ -> skip ;


listo eso es todo para tener un archivo ANTLR listo para compilarse.
### Pero donde quedaron los Trucos y Descubrimientos?

Trucos y Descubrimientos
* ANTLR divide un solo archivo (en la version 4) en tokens del lexer y reglas del parser.
* Utilizar mayusuculas a la izquierda de la declaracion para declarar TOKENS del lexer.
* Utilizar minusculas a la izquierda de la declaracion para declarar REGLAS del Parser.
* Se recomienda usar minusculas para la regla inicial del programa.