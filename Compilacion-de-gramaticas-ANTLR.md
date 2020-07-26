# Compilacion de ANTLR

Utilizaremos java para generar los archivos 'Lexer', 'Parser' y 'Listener' en cualquier lenguaje objetivo utilizando el JAR de ANTLR.

### Ejemplo de ejecucion y explicacion de parametros utilizados
`
java -jar 'Path to your ANTLR jar file' -Dlanguage=Python3 DecafGrammar.g4
`
### params:
1. -jar: Detallamos la direccion en la que se encuentra nuestro archivo JAR de ANTLR
2. -Dlanguage: Detallamos el tipo de lenguaje en que queremos nuestros ejecutables, el default es java.
3. -Direccion a nuestra gramatica ANTLR (.g4)