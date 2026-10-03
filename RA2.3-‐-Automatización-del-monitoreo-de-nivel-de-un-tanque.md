Welcome to the RA2.3-Automatizacion-Tanque wiki!
Proyecto individual de automatización industrial orientado al monitoreo del nivel de un tanque mediante lógica combinacional, CODESYS, OpenPLC y un prototipo físico con Arduino UNO.

El sistema utiliza tres señales digitales de nivel: **B1, B2 y B3**. Dependiendo de su combinación, se determina si el tanque se encuentra vacío, con nivel bajo, nivel correcto, nivel alto o si existe una combinación incoherente de sensores.

---

## 🎯 Objetivo general

Diseñar e implementar un sistema capaz de identificar el estado de nivel de un tanque utilizando tres señales digitales, visualizar su comportamiento mediante una HMI en CODESYS y validar posteriormente la misma lógica utilizando OpenPLC y hardware real.

---

## ⚙️ Variables principales

| Variable | Función |
|---|---|
| `START` | Habilita el sistema |
| `STOP` | Deshabilita el sistema |
| `RUN` | Indica que el sistema está funcionando |
| `B1` | Sensor de nivel inferior |
| `B2` | Sensor de nivel medio |
| `B3` | Sensor de nivel superior |
| `H1` | Nivel correcto |
| `H2` | Nivel bajo |
| `H3` | Nivel alto |
| `H4` | Tanque vacío |
| `H5` | Error o incoherencia de sensores |

---

## 🧠 Estados del tanque

| B1 | B2 | B3 | Salida | Estado |
|---:|---:|---:|---|---|
| 0 | 0 | 0 | H4 | Tanque vacío |
| 1 | 0 | 0 | H2 | Nivel bajo |
| 1 | 1 | 0 | H1 | Nivel correcto |
| 1 | 1 | 1 | H3 | Nivel alto |
| 0 | 1 | 0 | H5 | Error |
| 0 | 0 | 1 | H5 | Error |
| 1 | 0 | 1 | H5 | Error |
| 0 | 1 | 1 | H5 | Error |

> **Importante:** la combinación `000` representa un tanque vacío y no una falla.

---

## 🖥️ Tecnologías utilizadas

**CODESYS**

Se utiliza para implementar y simular la lógica de control, además de desarrollar una interfaz HMI desde la cual se pueden operar START, STOP y los sensores B1, B2 y B3.

**OpenPLC**

Se utiliza para reproducir la lógica mediante Ladder Diagram y posteriormente realizar la integración con el Arduino UNO.

**Arduino UNO**

Se utiliza como plataforma física para representar las entradas mediante pulsadores y switches y las salidas mediante LEDs.

---

## 📊 Estado actual del proyecto

| Etapa | Estado |
|---|---|
| Diseño de lógica combinacional | ✅ Completado |
| Tabla de verdad | ✅ Completada |
| Implementación en CODESYS | ✅ Completada |
| Pruebas en CODESYS | ✅ Completadas |
| HMI en CODESYS | ✅ Funcionando |
| Ladder en OpenPLC | ✅ Construido |
| Configuración Arduino + OpenPLC | 🔄 En proceso |
| Validación física | ⏳ Pendiente |
| Video final | ⏳ Pendiente |

---

# 📚 Documentación

La Wiki se divide en las siguientes secciones:

### ➡️ [1. Diseño y lógica](01-Diseno-y-logica)

Descripción del sistema, tabla de verdad, ecuaciones booleanas y diseño Ladder.

### ➡️ [2. Implementación en CODESYS](02-CODESYS)

Configuración del proyecto, lógica implementada, runtime, HMI y pruebas.

### ➡️ [3. Implementación en OpenPLC](03-OpenPLC)

Variables, direcciones de entrada y salida, Ladder y configuración para Arduino.

### ➡️ [4. Montaje físico](04-Hardware)

Arduino UNO, switches, pulsadores, LEDs, resistencias y conexiones eléctricas.

### ➡️ [5. Pruebas y resultados](05-Pruebas-y-resultados)

Validación de las ocho combinaciones posibles del tanque.

### ➡️ [6. Conclusiones](06-Conclusiones)

Resultados obtenidos y análisis del funcionamiento del sistema.

### ➡️ [7. Evidencias y entrega](07-Evidencias-y-entrega)

Capturas, archivos del proyecto, montaje físico y estructura de la entrega.

---

## 👨‍💻 Flujo general

```text
B1 ─┐
B2 ─┼──────────┐
B3 ─┘          │
               ▼
START ────► LÓGICA DE CONTROL ────► H1 - Correcto
STOP  ────►     RUN              ─► H2 - Bajo
                                   ► H3 - Alto
                                   ► H4 - Vacío
                                   ► H5 - Error



# 5. Pruebas y resultados

## Validación en CODESYS

La primera etapa de validación se realizó en CODESYS utilizando el runtime de simulación y la HMI desarrollada para el proyecto.

Se comprobaron las ocho combinaciones posibles de las señales B1, B2 y B3. También se verificó el funcionamiento de START, STOP y la variable interna RUN.

Los resultados obtenidos coincidieron con la tabla de verdad planteada durante el diseño.

| B1 | B2 | B3 | Resultado esperado | Resultado CODESYS |
|---:|---:|---:|---|---|
| 0 | 0 | 0 | H4 - Tanque vacío | ✅ Correcto |
| 1 | 0 | 0 | H2 - Nivel bajo | ✅ Correcto |
| 1 | 1 | 0 | H1 - Nivel correcto | ✅ Correcto |
| 1 | 1 | 1 | H3 - Nivel alto | ✅ Correcto |
| 0 | 1 | 0 | H5 - Error | ✅ Correcto |
| 0 | 0 | 1 | H5 - Error | ✅ Correcto |
| 1 | 0 | 1 | H5 - Error | ✅ Correcto |
| 0 | 1 | 1 | H5 - Error | ✅ Correcto |

También se comprobó que al activar START la variable RUN permanece habilitada y que al utilizar STOP se deshabilita el sistema y se apagan las salidas.

---

## Validación en OpenPLC

La lógica desarrollada en CODESYS fue reproducida en OpenPLC mediante Ladder Diagram.

Las entradas físicas correspondientes a START, STOP, B1, B2 y B3 fueron conectadas al Arduino UNO.

Durante las pruebas se verificó que OpenPLC detecta correctamente los cambios realizados mediante los pulsadores y switches físicos.

Esto permitió comprobar la comunicación entre:

```text
Pulsadores / Switches
        ↓
    Arduino UNO
        ↓
      OpenPLC
        ↓
    Lógica Ladder