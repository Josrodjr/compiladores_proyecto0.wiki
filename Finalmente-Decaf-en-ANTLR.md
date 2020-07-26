# Decaf en ANTLR

### Cambios razonables a la gramática original

* Se agrego blank para saltar los espacios, tabs y enters ya que no es un lenguaje donde juegue un factor importante la indentacion.
`BLANK: [ \t\r\n]+ -> skip ;`
* Definiciones de los tokens de letra y digito. 
`fragment DIGIT: [0-9];
LETTER: [a-z] | [A-Z];`
* Reemplazo de corchetes por parentesis y operador de opcionalidad 
Por ejemplo se cambio `location : (ID | ID '[' expression ']') ['.' location];` por
`location : (ID | ID '[' expression ']') ('.' location)?;`
* Se agrego un ';' en la revision de un statement 
`| location '=' expression ';'`

[Producto final](https://github.com/Josrodjr/compiladores_proyecto0/blob/master/decaf.g4)