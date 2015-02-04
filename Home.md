Bienvenidos a la wiki para Validar Letras!

###Character.isLetter
Método que comprueba que el carácter pasado como parámetro es una letra. Si es una letra devuelve true, si no devuelve false.

###Sintaxis
`public static boolean isLetter(char caracter)`

###Parametros
Carácter pasado como parámetro.

###Ejemplo
```   Character s;
    public void soloLetras(KeyEvent evt){
         s = evt.getKeyChar();
         if(!Character.isLetter(s) && s != KeyEvent.VK_SPACE){
            `evt.consume();
         }
     }
```
