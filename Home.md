Welcome to the bashpipeline wiki!

# Sequential flow

Explicaré este tipo de ejecución con un ejemplo.

```
#!/bin/bash
# 1) complex commands
...
# 2) complex commands
...
# 3) complex commands
...
# 4) complex commands
...
# 5) complex commands
...
exit 0
```

El problema con este script es que si en algún punto este script falla, para recuperar la ejecución, se tiene que ejecutar el script completamente, es decir, desde el principio, no hay un punto en el cuál podamos continuar la ejecución luego de que el problema en el script ha sido resuelto. Podemos separar procesos importantes dentro del script en scripts por separado que podemos nombrar (1.sh, 2.sh, 3.sh, 4.sh, etc):

**1.sh:**
```
#!/bin/bash
# complex commands
...
```

**2.sh:**
```
#!/bin/bash
# complex commands
...
```

**3.sh:**
```
#!/bin/bash
# complex commands
...
```

**4.sh:**
```
#!/bin/bash
# complex commands
...
```

**5.sh:**
```
#!/bin/bash
# complex commands
...
```
Con bash pipeline podemos modularizar el script en archivos secuenciales en un directorio y dejar que la
librería se encargue de ejecutarlos secuencialmente y verificar su estado de salida (exit code o return value).

Si la ejecución de alguno de estos scripts falla, podemos continuar la ejecución utilizar el comando *bp_continue.sh* de la siguiente
manera:
```
	$ bp_continue.sh 2.sh
```