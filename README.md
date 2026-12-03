# us-tilde
### Layout alternativa a US-INTL con enfoque en uso latinoamericano (Compatible con Windows).

*Windows keyboard layout for typing Spanish (ñ, á, ¿, ¡) on a US ANSI keyboard. Based on US-International, but `'` is the only dead key, so `"` `` ` `` `^` `~` work as usual when you code.*

El problema surgió así:

Me compré un teclado ANSI-US. Toda la vida usé el Latinoamericano o el Español.
Al pasarme al US me dí cuenta de que los símbolos para programar están muy bien distribuidos, pero me mata al escribir en mi lenguaje natural, faltandome la ñ y las tildes.

Existe el US-INTL (Windows), pero tiene muchas teclas muertas. Para escribir apóstrofes salen dobles (Un toque de ' -> ''), entre otros.
[@riesinger](https://github.com/riesinger) publicó [us-intl-altgr-dead-keys](https://github.com/riesinger/us-intl-altgr-dead-keys) que simula la distribución de Linux, pero no era suficiente, está orientado al alemán el cual no usa muchas tildes y le basta con usar AltGr, pero en mi caso, estoy acostumbrado a tocar la tecla ´ y luego la letra a colocar con tilde, por lo cual no es cómodo, siendo que a veces cambio entre teclados en español y haría que pierda la costumbre.

Así surgió este repo. Explicando este layout:
Está basado en el US-INTL. Tiene varios símbolos no utilizados en español por eso mismo, pero se busca asimilar la experiencia de un teclado español. Se agregan algunos símbolos como —, –, ª, º, de utilidad general.

### Cambios con respecto a INTL

- ' es la única tecla muerta: ' + vocal = á é í ó ú
- ' dos veces o ' + espacio = '
- " ` ^ ~ son teclas normales
- ' + c ya no da ç, ' + y ya no da ý
- AltGr + u = ü (antes ú)
- AltGr + 9 = ª, AltGr + 0 = º (antes ‘ ’)
- AltGr + - = — (antes ¥), con Shift = –
- AltGr + Shift + / = ¿ (también sin Shift, como en INTL base)

*Nota:* ñ sigue estando en AltGr + n

### Instalación

### [Descargar la última versión](https://github.com/IgnacioRodriguez01/us-tilde/releases/latest)

Descomprimí el zip, y ejecutá setup.exe en su misma carpeta.
 
Toda la carpeta [ustilde/](ustilde/) es el resultado tal cual de la compilación de [ustilde.klc](ustilde.klc) con la herramienta [Microsoft Keyboard Layout Creator 1.4 (MSKLC)](https://www.microsoft.com/en-us/download/details.aspx?id=102134).

El instalador no está firmado, por lo que Windows puede mostrar una advertencia al abrirlo. Si no confiás en ejecutar el .exe, pasá a *"Compilar uno mismo"*

Se instala por default en el lenguaje Español Latinoamérica, pero sos libre de luego asignar el teclado a otro idioma y quitar este mismo.
Hacer log out de la cuenta una vez instalado para que se apliquen correctamente los cambios.

### Compilar uno mismo
 Basta con descargar la herramienta MSKLC antes mencionada, cargar el .klc y compilarlo por tu cuenta.

*ñoño, ñandú, pingüino, '¡ulalá!'* sin cambiar de layout!