# Tectuinno IDE — Wiki

Bienvenido a la documentación oficial de Tectuinno IDE, un entorno de desarrollo de escritorio enfocado en la programación y carga de firmware para el microcontrolador Tectuinno, basado en RISC-V e implementado inicialmente sobre FPGA.

Esta Wiki está diseñada para que estudiantes (especialmente de Ingeniería en Sistemas) puedan aprender a usar el IDE de forma autónoma, con guías claras, pasos verificables y soluciones a problemas comunes.

***

## ¿Qué es Tectuinno IDE?

Tectuinno IDE es una aplicación de escritorio desarrollada en Java (Swing) que integra:
* Editor de ensamblador con resaltado de sintaxis.
* Toolchain de ensamblado para generar binario/hex a partir de código ASM.
* Programación del microcontrolador por: 
  * USB/Serial
  * WiFi (TCP)

El objetivo es proporcionar una experiencia de desarrollo práctica para aprender programación de bajo nivel y flujo completo código → binario → carga → ejecución sobre hardware real.

***

## ¿Para qué sirve?

* Escribir programas en ensamblador para el microcontrolador Tectuinno.
* Ensamblar el código y obtener:
  * Listado ensamblado
  * Binario / hexadecimal

* Programar el microcontrolador:
  * Por USB/Serial (cuando la placa está conectada por cable)
  * Por WiFi (cuando se usa el programador inalámbrico)

***

## ¿Qué NO es?

* No es un IDE generalista tipo VS Code.
* No es (aún) un IDE de C/C++ para Tectuinno (eso se documentará conforme avance el toolchain en C).
* No pretende ocultar el flujo del hardware: el enfoque es educativo y técnico, con visibilidad del proceso.

***

## Estado actual del IDE

A nivel general, el IDE ya permite:

* Flujo de ensamblado completo y generación de salida lista para programar.
* Programación por USB y por WiFi.
* Consolas de salida para diagnóstico y seguimiento del proceso.

Notas relevantes:
En Linux, la apertura de puertos puede requerir permisos (ver sección de instalación/ejecución en Linux cuando se documente).

***

## Soporte y contribuciones

Si encuentras un problema o un comportamiento inesperado:

* Revisa primero la sección de Troubleshooting (se irá agregando paso a paso).
* Si el problema persiste, abre un Issue en GitHub con:
  * Sistema operativo
  * Versión del IDE
  * Pasos para reproducir
  * Capturas o logs de la consola del IDE
