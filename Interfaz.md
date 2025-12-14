# Interfaz del Tectuinno IDE

Esta sección describe **en detalle la interfaz gráfica del Tectuinno IDE**, explicando cada menú, botón y área visible, con el objetivo de que el estudiante **comprenda exactamente qué hace cada opción y cómo se relaciona con el flujo de trabajo**.

El diseño del IDE está pensado para reflejar el proceso real de desarrollo embebido: **escribir código → ensamblar → analizar resultados → programar el microcontrolador**.

---

## 1. Ventana principal

La ventana principal es el contenedor de todo el entorno de trabajo. En ella se integran:

* Menú superior
* Barra de acciones (botones)
* Editor de código ensamblador
* Área de consolas de salida

En la barra de título se muestra el nombre **Tectuinno IDE**.

---

## 2. Menú superior

<img width="1920" height="1002" alt="Captura desde 2025-12-14 01-43-15" src="https://github.com/user-attachments/assets/1d6c4643-b05a-4902-90e8-34f5e9ca63cd" />

El menú superior agrupa las funciones principales del IDE y está organizado para acceder a las acciones básicas de edición y manejo de archivos.

### 2.1 Menú **Archivo**

Este menú contiene las opciones relacionadas con la gestión de archivos de código ensamblador.

Opciones disponibles:

* **Nuevo → Fichero ASM Risc‑V**
  Crea un nuevo archivo de código ensamblador RISC‑V listo para comenzar a programar.

* **Guardar**
  Guarda el archivo `.asm` actualmente abierto.

* **Abrir**
  Permite abrir un archivo ensamblador existente desde el sistema de archivos.

* **Ejemplos**
  Muestra ejemplos de código incluidos para referencia y aprendizaje.

---

### 2.2 Menú **Editar**

<img width="1920" height="1002" alt="Captura desde 2025-12-14 01-51-09" src="https://github.com/user-attachments/assets/7719a8a7-a5c9-4d2a-a8fd-8c07df6ac754" />

Este menú agrupa las acciones básicas de edición dentro del editor ensamblador.

Entre las funciones típicas se incluyen:

* Copiar
* Cortar
* Pegar
* Deshacer
* Rehacer
* Ajustes relacionados con el tamaño de fuente

Estas opciones permiten trabajar cómodamente con el código sin salir del entorno.

---

## 3. Barra de acciones (botones)

Debajo del menú superior se encuentra la barra de acciones, que proporciona **accesos directos a las funciones más utilizadas** durante el desarrollo.

Los botones visibles corresponden al flujo principal del IDE:

* **Verificar**
  Analiza el código ensamblador y comprueba que no existan errores léxicos, sintácticos o semánticos.

* **Convertir**
  Convierte el código ensamblador en su representación binaria y hexadecimal.

* **Enviar**
  Envía el programa generado al microcontrolador Tectuinno mediante el método seleccionado.

* **Selector de puerto**
  Permite elegir el puerto de comunicación USB/Serial disponible.

* **Escanear**
  Escanea los dispositivos o programadores disponibles.

* **WiFi Programmer**
  Abre el módulo de programación inalámbrica para enviar el programa vía WiFi.

Esta barra está diseñada para que el estudiante pueda ejecutar todo el proceso **sin navegar constantemente por los menús**.

---

## 4. Editor ensamblador

El editor ensamblador ocupa la parte central de la ventana y es el área principal de trabajo.

Características:

* Escritura de código en ensamblador RISC‑V
* Resaltado de sintaxis
* Soporte para comentarios y etiquetas
* Identificación visual del archivo activo

El editor está pensado para favorecer la lectura clara del código y el aprendizaje progresivo del lenguaje ensamblador.

---

## 5. Área de archivos abiertos

Debajo del editor se muestra una pestaña con el nombre del archivo actualmente abierto (por ejemplo, `teste.asm`).

Esto permite:

* Identificar rápidamente el archivo activo
* Trabajar con uno o varios archivos de forma organizada

---

## 6. Consolas de salida

En la parte inferior del IDE se encuentran las **consolas de salida**, organizadas en pestañas numeradas. Estas consolas muestran información clave del proceso interno del IDE.

### 6.1 Consola **1 – Tokens**

Muestra la lista de tokens generados durante el análisis léxico del código ensamblador.

Es útil para:

* Comprender cómo el IDE interpreta el código
* Depurar errores léxicos
* Aprender el funcionamiento interno del ensamblador

---

### 6.2 Consola **2 – Resultado**

Muestra el resultado general del proceso de ensamblado, incluyendo mensajes de éxito o error.

---

### 6.3 Consola **3 – Disassembly**

Presenta el código desensamblado, permitiendo observar cómo el binario generado se traduce nuevamente a instrucciones.

---

### 6.4 Consola **4 – Trama**

Muestra la trama de datos que será enviada al microcontrolador durante el proceso de programación.

Esta consola es especialmente útil para:

* Entender el formato de envío
* Depuración avanzada
* Análisis del protocolo de programación

---

## 7. Flujo de trabajo recomendado

El uso típico del IDE sigue este orden:

1. Crear o abrir un archivo ensamblador
2. Escribir el código en el editor
3. Verificar el código
4. Convertir a binario/hexadecimal
5. Revisar las consolas de salida
6. Enviar el programa al microcontrolador por USB o WiFi

---

## Conclusión

La interfaz del Tectuinno IDE está diseñada para:

* Ser clara y directa
* Facilitar el aprendizaje del ensamblador RISC‑V
* Mostrar el proceso interno sin ocultar detalles importantes

Comprender cada sección del IDE es el primer paso para aprovechar todo su potencial en el desarrollo con el microcontrolador Tectuinno.                       