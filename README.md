# Comparativa entre Lenguaje de Programación y Lenguaje de Descripción de Hardware

Un **lenguaje de programación** se utiliza para desarrollar software que se ejecuta en un procesador o microcontrolador. Define una serie de instrucciones secuenciales que controlan el flujo del programa. Ejemplos comunes incluyen C, C++, Python, entre otros.

Por otro lado, un **lenguaje de descripción de hardware (HDL)** como VHDL o Verilog se emplea para modelar y describir circuitos digitales. A diferencia del software, los HDL permiten describir comportamientos paralelos, estructurales y temporales de hardware que posteriormente pueden ser sintetizados en dispositivos físicos como FPGAs.

## Diferencias clave

| Característica | Lenguaje de Programación | Lenguaje de Descripción de Hardware |
|----------------|---------------------------|--------------------------------------|
| Propósito | Programar lógica ejecutable | Describir hardware digital |
| Ejecución | Secuencial | Paralela |
| Nivel | Abstracto | Bajo nivel, cercano al hardware |
| Resultado | Código que corre en CPU | Circuito que corre en FPGA/ASIC |
| Ejemplos | C, Python | VHDL, Verilog |

---

# Comparativa entre Microcontrolador, Microprocesador, FPGA y PLD

## Microcontrolador

Es un circuito integrado que combina CPU, memoria y periféricos en un solo chip. Se utiliza en sistemas embebidos para realizar tareas específicas. Se programa en lenguajes como C o Python.

**Ejemplo:** ESP32, STM32, Arduino UNO.

## Microprocesador

Es la unidad central de procesamiento (CPU) sin periféricos integrados. Se usa en sistemas más complejos como computadoras. Requiere memoria y dispositivos externos para operar.

**Ejemplo:** Intel Core i5, AMD Ryzen.

## FPGA (Field-Programmable Gate Array)

Es un dispositivo lógico programable que puede configurarse para implementar circuitos digitales personalizados. Se programa usando HDL. Ofrece alta velocidad y concurrencia.

**Ejemplo:** Xilinx Spartan-6, Intel Cyclone V.

## PLD (Programmable Logic Device)

Es un término general que engloba dispositivos lógicos programables como FPGAs y CPLDs. Permiten personalizar funciones lógicas sin crear circuitos físicos desde cero.

---

# Ventajas y Desventajas de Cada Sistema

| Sistema | Ventajas | Desventajas |
|----------|-----------|-------------|
| **Microcontrolador** | Integración completa (CPU, memoria y periféricos en un solo chip). Bajo consumo de energía. Costo reducido. Ideal para tareas específicas en sistemas embebidos. Fácil programación (C, Arduino, MicroPython). | Limitada capacidad de procesamiento. Menor velocidad que un microprocesador. Poca memoria y almacenamiento. No apto para aplicaciones complejas o multitarea. |
| **Microprocesador** | Alta capacidad de procesamiento. Mayor velocidad y rendimiento. Ideal para sistemas operativos completos (Windows, Linux). Gran capacidad de memoria y soporte de periféricos externos. | Mayor consumo energético. Costo más alto. Requiere componentes externos (RAM, almacenamiento, etc.). No es adecuado para sistemas embebidos simples. |
| **FPGA (Field-Programmable Gate Array)** | Altísimo paralelismo (procesamiento simultáneo). Reconfigurable: puede modificarse el hardware sin cambiar el chip. Ideal para prototipos de hardware y procesamiento en tiempo real. Excelente rendimiento en tareas lógicas complejas. | Programación más compleja (requiere VHDL o Verilog). Mayor consumo de energía que un microcontrolador. Costo elevado comparado con soluciones simples. Tiempo de desarrollo más largo. |
| **PLD (Programmable Logic Device)** | Permite crear lógica personalizada sin fabricar un chip desde cero. Reconfigurable y versátil. Útil para prototipado y pequeñas implementaciones digitales. Menor costo que un ASIC. | Menor capacidad y velocidad que una FPGA. No siempre apto para proyectos de gran escala. Programación técnica (requiere conocimientos de HDL). |

---

# Lenguajes más usados en proyectos de hardware

En el desarrollo de hardware embebido, los lenguajes más utilizados incluyen:

- **C/C++:** Lenguaje principal para programar microcontroladores debido a su eficiencia y control a bajo nivel.  
- **Python:** Usado con MicroPython en plataformas como ESP32 para desarrollo rápido y didáctico.  
- **VHDL/Verilog:** Para el diseño de hardware digital en FPGAs.  
- **Rust:** Lenguaje moderno que empieza a ganar terreno por su seguridad de memoria en entornos embebidos.

Estos lenguajes permiten cubrir diferentes necesidades, desde la configuración de periféricos hasta el diseño del circuito lógico mismo.

---

# Propuesta de una solución tecnológica embebida

Se propone el desarrollo de un sistema embebido basado en el microcontrolador **ESP32**, que integre conectividad inalámbrica (WiFi y Bluetooth) y permita monitorear variables físicas como temperatura, humedad y luminosidad.

## Componentes del sistema

- **Microcontrolador:** ESP32  
- **Sensores:** DHT11 (temperatura/humedad), LDR (luz)  
- **Actuadores:** LEDs o relevadores según el caso  
- **Conectividad:** WiFi para enviar datos a un servidor o nube  

---

# Programación de hardware (ejemplo de BSP)

Para programar el ESP32 se utilizará el **ESP-IDF (Espressif IoT Development Framework)**, que es el **Board Support Package (BSP)** oficial de Espressif.  
Este framework proporciona:

- Drivers para manejar periféricos internos.  
- Librerías para conectividad.  
- Herramientas de compilación y depuración.  

Alternativamente, se puede utilizar el entorno **Arduino IDE**, que facilita el desarrollo y es ampliamente adoptado.

---

# Ejemplo de código para ESP32

A continuación se muestra un ejemplo en **Arduino (C++)** para leer temperatura y humedad con un sensor **DHT11** y mostrar los datos por el puerto serial:

```cpp
#include <DHT.h>

// Definiciones
#define DHTPIN 4          // Pin de datos del sensor DHT11
#define DHTTYPE DHT11     // Tipo de sensor

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
  Serial.println("Sistema de monitoreo con ESP32 iniciado");
}

void loop() {
  float temperatura = dht.readTemperature();
  float humedad = dht.readHumidity();

  if (isnan(temperatura) || isnan(humedad)) {
    Serial.println("Error al leer el sensor DHT11");
    return;
  }

  Serial.print("Temperatura: ");
  Serial.print(temperatura);
  Serial.println(" °C");

  Serial.print("Humedad: ");
  Serial.print(humedad);
  Serial.println(" %");

  delay(2000); // Espera 2 segundos antes de la siguiente lectura
}
