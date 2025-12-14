# Ejecución del Tectuinno IDE

En esta sección se explica **cómo obtener y ejecutar el Tectuinno IDE**.  
El IDE **no requiere instalación**, ya que se distribuye como un archivo ejecutable **`.jar`** de Java.

---

## Descarga del IDE

El **IDE oficial** se descarga únicamente desde el repositorio oficial de Tectuinno:

https://github.com/TectuinnoOF/Tectuinno-IDE

Se recomienda **no descargar versiones de fuentes no oficiales** para evitar incompatibilidades o errores.

---

## Consideraciones importantes

- El archivo del IDE es un **`.jar` ejecutable**.
- No se instala en el sistema.
- No modifica el sistema operativo.
- Solo requiere que **Java JDK 21** esté correctamente instalado.

---

## Ejecución en Windows

En Windows, el IDE puede ejecutarse de forma gráfica sin usar la terminal.

### Opción 1: Doble clic

1. Ubica el archivo `Tectuinno-IDE.jar`.
2. Haz **doble clic** sobre el archivo.
3. El IDE se abrirá automáticamente.

---

### Opción 2: Abrir con Java

Si el doble clic no funciona:

1. Haz clic derecho sobre el archivo `.jar`.
2. Selecciona **“Abrir con” → Java**.

---

## Ejecución en Linux

En Linux, el IDE puede ejecutarse tanto de forma gráfica como desde la terminal.

### Opción 1: Doble clic

1. Asegúrate de que el archivo tenga permisos de ejecución.
2. Haz **doble clic** sobre el archivo `.jar`.

En algunos entornos de escritorio, puede solicitarse confirmar con qué aplicación abrir el archivo (Java).

---

### Opción 2: Ejecución desde la terminal

Ubícate en el directorio donde se encuentra el archivo y ejecuta:

```bash
java -jar Tectuinno-IDE.jar
```

---

### Ejecución con permisos elevados (Linux)

Si el IDE **no detecta puertos COM o conexiones USB**, puede ser un problema de permisos del sistema.

En ese caso, puedes ejecutar el IDE con privilegios de administrador:

```bash
sudo java -jar Tectuinno-IDE.jar
```

> **Nota:**  
> Ejecutar el IDE con `sudo` es solo una solución temporal.  
> La configuración correcta de permisos de usuario para puertos serie se documenta en la sección de *Troubleshooting*.

---

## Verificación de ejecución

Al iniciar correctamente:

- Se mostrará la ventana principal del Tectuinno IDE.
- El editor de ensamblador estará disponible.
- Las opciones de programación USB y WiFi estarán accesibles desde el menú correspondiente.

---

## Resumen

- El IDE **no se instala**, solo se ejecuta.
- Es un archivo **`.jar`** de Java.
- En Windows: doble clic o “Abrir con Java”.
- En Linux: `java -jar` o `sudo java -jar` si hay problemas de permisos.

---

Si el IDE no se abre o no reconoce dispositivos, consulta la sección de **Solución de problemas** en esta Wiki.