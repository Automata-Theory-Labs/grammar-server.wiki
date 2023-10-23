## Gramáticas válidas

Para que el programa reconozca una gramática correctamete esta debe estar en el siguiente formato:

1. Cada línea de la gramática debe seguir el siguiente formato: no-terminal -> producción1 | producción2 | producción3 ... Donde "no-terminal" representa un símbolo no terminal y "producción" representa una secuencia de símbolos terminales y/o no terminales.

2. Los no terminales deben tener el siguiente formato: si la longitud es 1, debe ser una letra mayúscula; de lo contrario, puede ser una combinación de letras mayúsculas y números.

3. Los terminales son representados por palabras en minúscula y números individuales.

4. Las producciones pueden contener tanto símbolos terminales como no terminales, y cada regla dentro de una producción puede ser terminal o no terminal.

5. Las producciones se separan por el símbolo "|" y los símbolos dentro de una producción se separan por espacios.

6. El no terminal de la primera línea de la gramática será definido como simbolo inicial si no se especifica.

7. Si no se define un símbolo inicial, el programa creará automáticamente un nuevo no terminal como el símbolo inicial.

8. Epsilon debe ser representado por ϵ

## Ejemplos

Ejemplos válidos:

- [Ejemplo standard](https://github.com/chamale-rac/grammar-server/blob/main/docs/test_standard.txt)
- [Ejemplo sencillo](https://github.com/chamale-rac/grammar-server/blob/main/docs/test_easy.txt)
- [Ejemplo normal](https://github.com/chamale-rac/grammar-server/blob/main/docs/test_normal.txt)
- [Ejemplo dificil](https://github.com/chamale-rac/grammar-server/blob/main/docs/test_hard.txt)

[Ejemplo en vivo](https://igrammar.onrender.com/?grammar=RSUyMC0lM0UlMjBUJTIwWCUwQVglMjAtJTNFJTIwJTJCJTIwVCUyMFglMjAlN0MlMjAlQ0YlQjUlMEFUJTIwLSUzRSUyMEYlMjBZJTBBWSUyMC0lM0UlMjAqJTIwRiUyMFklMjAlN0MlMjAlQ0YlQjUlMEFGJTIwLSUzRSUyMCglMjBFJTIwKSUyMCU3QyUyMGlk&initialSymbol=RQ%3D%3D&prefix=WEQ%3D&sentence=KCUyMGlkJTIwKiUyMGlkJTIwKSUyMCUyQiUyMGlk) 