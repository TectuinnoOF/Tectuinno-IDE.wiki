# Requisitos del sistema

Esta sección describe los **requisitos mínimos necesarios** para ejecutar correctamente el **Tectuinno IDE** y trabajar con el microcontrolador Tectuinno.

El IDE es una aplicación ligera y multiplataforma, por lo que los requisitos son intencionalmente sencillos.

---

## Java requerido

El **Tectuinno IDE requiere Java JDK 21** para su ejecución.

No es necesario instalar ningún framework adicional ni dependencias externas.

### Verificar si Java ya está instalado

Desde una terminal, ejecuta:

```bash
java --version
```

Si la versión es **21** o superior, no es necesario instalar nada más.

---

## Instalación de Java JDK 21

### Opción recomendada (**todas las plataformas**)

Descarga el JDK oficial desde:

https://www.oracle.com/java/technologies/downloads/

También puedes usar distribuciones compatibles como:

- Eclipse Temurin (Adoptium)
- Amazon Corretto

Cualquiera de estas opciones es válida, siempre que la versión sea **Java 21**.

---

### Instalación en Windows

1. Descarga el instalador del JDK 21.
2. Ejecuta el instalador y sigue los pasos.
3. Verifica la instalación usando la consola (Símbolo del sistema o Windows PowerShell).

```bash
java --version
```

---

### Instalación en Linux (Ubuntu y derivados)

Instalación usando el gestor de paquetes:

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

Verificación:

```bash
java --version
```

---

## Hardware compatible

### FPGA soportada

Actualmente, el microcontrolador Tectuinno está implementado y probado sobre:

- **Tang Nano 9K (GW1NR)**

Otras FPGAs podrán documentarse conforme se validen oficialmente.

---

### Cables necesarios

Dependiendo del método de programación:

- **USB**
  - Cable USB compatible con la placa Tang Nano
- **WiFi**
  - Módulo o programador WiFi compatible con Tectuinno

---

## Drivers y permisos

### Windows

- En la mayoría de los casos, los drivers USB se instalan automáticamente.
- El microcontrolador aparecerá como un **puerto COM**.

---

### Linux

- El dispositivo puede aparecer como:
  - `/dev/ttyUSB0`
  - `/dev/ttyUSB1`

En algunos sistemas, puede ser necesario ejecutar el IDE con permisos elevados o configurar el usuario para acceder a puertos serie.
Este tema se documenta con más detalle en la sección **Ejecución del IDE**.

---

## Resumen rápido

- Java JDK **21**
- FPGA **Tang Nano 9K**
- Cable USB o programador WiFi
- No requiere instalación del IDE