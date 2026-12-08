# Proyecto de Autotrónica: Sistema de Adquisición y Registro de Datos Vehiculares

## Introducción

Este repositorio presenta el desarrollo e implementación de un **sistema electrónico de adquisición de datos (*datalogger*) vehicular** basado en el microcontrolador **Arduino Nano**, diseñado para monitorear y registrar variables dinámicas clave durante pruebas de conducción en condiciones reales[cite: 2, 3].

El sistema integra distintos sensores y módulos periféricos sobre una placa de circuito impreso (**PCB**) diseñada en Proteus, permitiendo recolectar información de forma sincronizada y almacenarla en una tarjeta **MicroSD** (en formato `.CSV`) para su posterior análisis[cite: 2, 3]. Entre las variables capturadas se encuentran:

* **Ángulo y sentido de giro del volante:** mediante el sensor magnético rotativo sin contacto **AS5600**, con botón de calibración a `0°` e indicador visual LED[cite: 2, 3].
* **Temperatura de frenado:** mediante el sensor infrarrojo sin contacto **MLX90614** orientado hacia el disco de freno[cite: 2, 3].
* **Geolocalización:** mediante el módulo **GPS NEO-6M** (latitud y longitud)[cite: 2, 3].
* **Marca de tiempo:** mediante el reloj en tiempo real **DS3231** (fecha y hora)[cite: 2, 3].

El prototipo fue ensamblado, programado en el IDE de Arduino y puesto a prueba en ruta sobre un vehículo **Volkswagen**, logrando registrar datos en tiempo real para su posterior evaluación[cite: 2]. En este repositorio encontrarás el **código de Arduino Nano**, la **hoja de cálculo del informe** y el **video demostrativo** del funcionamiento del sistema[cite: 1, 2].
