# RA2.3 - Automatización del monitoreo de nivel de un tanque

Proyecto individual de automatización industrial orientado al monitoreo del nivel de un tanque mediante lógica combinacional, CODESYS, OpenPLC y un prototipo físico con Arduino UNO.

El sistema utiliza tres señales digitales de nivel: **B1, B2 y B3**. Dependiendo de su combinación, el sistema determina si el tanque se encuentra vacío, con nivel bajo, nivel correcto, nivel alto o si existe una combinación incoherente entre los sensores.

---

## 🎯 Objetivo general

Diseñar e implementar un sistema capaz de identificar el estado de nivel de un tanque utilizando tres señales digitales, visualizar su funcionamiento mediante una HMI desarrollada en CODESYS y validar posteriormente la misma lógica utilizando OpenPLC y hardware físico basado en Arduino UNO.

---

# 1. Diseño de la solución

## Funcionamiento general

Los tres sensores se encuentran ubicados conceptualmente a diferentes alturas del tanque:

```text
        TANQUE
     ┌───────────┐
B3 ──┤ ●         │  Nivel superior
     │           │
B2 ──┤ ●         │  Nivel medio
     │           │
B1 ──┤ ●         │  Nivel inferior
     └───────────┘
```

La lógica considera que el tanque se llena desde la parte inferior hacia la superior.

Por esta razón, algunas combinaciones son normales y otras representan posibles fallos de sensores.

Por ejemplo, si B2 detecta líquido pero B1 no lo detecta, existe una condición incoherente.

---

## ⚙️ Variables principales

| Variable | Función |
|---|---|
| `START` | Habilita el funcionamiento del sistema |
| `STOP` | Detiene el sistema |
| `RUN` | Indica que el sistema se encuentra habilitado |
| `B1` | Sensor de nivel inferior |
| `B2` | Sensor de nivel medio |
| `B3` | Sensor de nivel superior |
| `H1` | Nivel correcto |
| `H2` | Nivel bajo |
| `H3` | Nivel alto |
| `H4` | Tanque vacío |
| `H5` | Error o incoherencia de sensores |

---

# 2. Tabla de verdad

Las ocho combinaciones posibles de B1, B2 y B3 se analizaron para establecer el comportamiento del sistema.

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

> **Importante:** la combinación `000` representa un tanque vacío y no se considera una falla.

Las combinaciones asociadas con H5 corresponden a estados donde un sensor superior detecta líquido mientras uno inferior no lo hace.

---

# 3. Ecuaciones lógicas

Las ecuaciones utilizadas para representar las salidas son:

```text
H1 = RUN AND B1 AND B2 AND NOT B3

H2 = RUN AND B1 AND NOT B2 AND NOT B3

H3 = RUN AND B1 AND B2 AND B3

H4 = RUN AND NOT B1 AND NOT B2 AND NOT B3

H5 = RUN AND ((B2 AND NOT B1) OR (B3 AND NOT B2))
```

La variable `RUN` permite habilitar o deshabilitar todas las salidas del sistema mediante START y STOP.

---

# 4. Diseño Ladder

La lógica de habilitación utiliza START y STOP sobre la variable RUN.

```text
[ START ] ---------------------------- (SET RUN)

[ STOP  ] ---------------------------- (RESET RUN)
```

Las salidas de nivel se representan de la siguiente forma:

```text
[RUN]--[B1]--[B2]--[/B3]---------------(H1)

[RUN]--[B1]--[/B2]--[/B3]--------------(H2)

[RUN]--[B1]--[B2]--[B3]----------------(H3)

[RUN]--[/B1]--[/B2]--[/B3]-------------(H4)

             +--[B2]--[/B1]--+
[RUN]--------|                |---------(H5)
             +--[B3]--[/B2]--+
```

Los contactos representados como `/B1`, `/B2` o `/B3` corresponden a contactos normalmente cerrados.

---

# 5. Implementación en CODESYS

La primera implementación y validación del sistema se realizó utilizando **CODESYS V3.5**.

Se configuró una tarea cíclica encargada de ejecutar la lógica de control.

La lógica utilizada en la implementación fue:

```iecst
IF START THEN
    RUN := TRUE;
END_IF;

IF STOP THEN
    RUN := FALSE;
END_IF;

H1 := RUN AND B1 AND B2 AND NOT B3;
H2 := RUN AND B1 AND NOT B2 AND NOT B3;
H3 := RUN AND B1 AND B2 AND B3;
H4 := RUN AND NOT B1 AND NOT B2 AND NOT B3;
H5 := RUN AND ((B2 AND NOT B1) OR (B3 AND NOT B2));
```

Esta implementación representa la misma lógica diseñada previamente mediante Ladder.

---

## HMI en CODESYS

También se desarrolló una HMI para facilitar la visualización y prueba del sistema.

La interfaz contiene:

- Pulsador START.
- Pulsador STOP.
- Interruptor B1.
- Interruptor B2.
- Interruptor B3.
- Indicador RUN.
- Indicadores H1, H2, H3, H4 y H5.

Los indicadores se diferenciaron utilizando distintos colores:

| Indicador | Estado | Color |
|---|---|---|
| RUN | Sistema activo | Verde |
| H1 | Nivel correcto | Verde |
| H2 | Nivel bajo | Amarillo |
| H3 | Nivel alto | Rojo |
| H4 | Tanque vacío | Azul |
| H5 | Error | Gris |

La HMI permitió probar las diferentes combinaciones sin necesidad de utilizar inicialmente el hardware físico.

---

# 6. Pruebas en CODESYS

Las ocho combinaciones de B1, B2 y B3 fueron comprobadas mediante la simulación y la HMI.

| B1 | B2 | B3 | Resultado esperado | Resultado |
|---:|---:|---:|---|---|
| 0 | 0 | 0 | H4 - Tanque vacío | ✅ Correcto |
| 1 | 0 | 0 | H2 - Nivel bajo | ✅ Correcto |
| 1 | 1 | 0 | H1 - Nivel correcto | ✅ Correcto |
| 1 | 1 | 1 | H3 - Nivel alto | ✅ Correcto |
| 0 | 1 | 0 | H5 - Error | ✅ Correcto |
| 0 | 0 | 1 | H5 - Error | ✅ Correcto |
| 1 | 0 | 1 | H5 - Error | ✅ Correcto |
| 0 | 1 | 1 | H5 - Error | ✅ Correcto |

También se verificó el funcionamiento de START y STOP.

| Acción | Resultado |
|---|---|
| Pulsar START | RUN pasa a TRUE |
| Soltar START | RUN permanece activo |
| Pulsar STOP | RUN pasa a FALSE |
| RUN = FALSE | Todas las salidas H1-H5 se apagan |

La simulación en CODESYS permitió comprobar correctamente el comportamiento de la lógica diseñada.

---

# 7. Implementación en OpenPLC

Después de validar el sistema en CODESYS, la lógica fue reproducida en **OpenPLC Editor** utilizando Ladder Diagram.

Las variables utilizadas fueron asignadas a las siguientes direcciones:

| Variable | Dirección OpenPLC |
|---|---|
| START | `%IX0.0` |
| STOP | `%IX0.1` |
| B1 | `%IX0.2` |
| B2 | `%IX0.3` |
| B3 | `%IX0.4` |
| RUN | Variable interna |
| H1 | `%QX0.0` |
| H2 | `%QX0.1` |
| H3 | `%QX0.2` |
| H4 | `%QX0.3` |
| H5 | `%QX0.4` |

El programa Ladder mantiene la misma estructura utilizada durante el diseño lógico.

---

# 8. Montaje físico

Para representar físicamente el proceso se utilizó un Arduino UNO conectado a una protoboard.

## Componentes

- 1 Arduino UNO.
- 1 protoboard.
- 2 pulsadores.
- 3 switches.
- 5 LEDs.
- 5 resistencias de 220 Ω.
- Resistencias de 10 kΩ para las entradas.
- Cables jumper.
- Cable USB.

---

## Distribución prevista de pines

| Pin Arduino | Elemento |
|---|---|
| D2 | START |
| D3 | STOP |
| D4 | B1 |
| D5 | B2 |
| D6 | B3 |
| D8 | H1 |
| D9 | H2 |
| D10 | H3 |
| D11 | H4 |
| D12 | H5 |

---

## Circuito de entrada

Los pulsadores y switches utilizan una resistencia de 10 kΩ como pull-down.

```text
5V
 |
[Pulsador / Switch]
 |
 +------------> Entrada Arduino
 |
[10 kΩ]
 |
GND
```

Cuando el interruptor está abierto, la entrada permanece en nivel lógico 0.

Cuando se activa el interruptor, la entrada recibe 5 V y pasa a nivel lógico 1.

---

## Circuito de salida

Las salidas se representan mediante LEDs.

```text
Salida Arduino
      |
     LED
      |
    220 Ω
      |
     GND
```

La resistencia de 220 Ω se utiliza para limitar la corriente que atraviesa cada LED.

---

# 9. Validación con OpenPLC y hardware

Durante la integración entre OpenPLC y Arduino UNO se logró detectar correctamente el comportamiento de las entradas físicas.

Los pulsadores START y STOP y los switches correspondientes a B1, B2 y B3 fueron reconocidos por OpenPLC.

El flujo comprobado fue:

```text
Pulsadores / Switches
        |
        v
    Arduino UNO
        |
        v
      OpenPLC
        |
        v
    Lógica Ladder
```

Los cambios físicos realizados sobre los switches fueron reflejados correctamente en las variables de entrada de OpenPLC.

---

# 10. Estado de las salidas físicas

Durante las pruebas realizadas se presentó un inconveniente en la etapa de salida del montaje.

Aunque OpenPLC reconoce correctamente las entradas físicas, los LEDs utilizados para representar H1, H2, H3, H4 y H5 no encendieron de la forma esperada durante la validación.

Por esta razón, la comprobación de las salidas se complementó mediante la simulación y la lógica previamente validada en CODESYS.

El comportamiento lógico esperado de las salidas es:

| B1 | B2 | B3 | H1 | H2 | H3 | H4 | H5 | Estado |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Vacío |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | Bajo |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | Correcto |
| 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | Alto |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | Error |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | Error |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | Error |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | Error |

---

## Estado actual de la validación

| Elemento | Resultado |
|---|---|
| Lógica combinacional | ✅ Validada |
| CODESYS | ✅ Funcionando |
| HMI | ✅ Funcionando |
| START en CODESYS | ✅ |
| STOP en CODESYS | ✅ |
| B1-B3 en CODESYS | ✅ |
| Arduino UNO reconocido | ✅ |
| START físico | ✅ Detectado |
| STOP físico | ✅ Detectado |
| B1 físico | ✅ Detectado |
| B2 físico | ✅ Detectado |
| B3 físico | ✅ Detectado |
| Ladder OpenPLC | ✅ Implementado |
| LEDs H1-H5 | ⚠️ Pendiente de corrección física |

---

# 11. Análisis de resultados

Las pruebas realizadas permitieron comprobar que la lógica combinacional diseñada funciona correctamente durante la simulación en CODESYS.

La HMI facilitó la comprobación de todos los estados posibles del sistema.

Posteriormente, la integración con OpenPLC y Arduino permitió comprobar la lectura de entradas físicas mediante pulsadores y switches.

La condición `000` fue interpretada correctamente como tanque vacío, mientras que las combinaciones incoherentes se asociaron a la salida H5.

Durante la etapa física se presentó un inconveniente con los LEDs utilizados como salidas. Debido a esto, la validación física completa de H1 a H5 quedó pendiente.

Sin embargo, la lectura de entradas reales y el comportamiento de la lógica en simulación pudieron ser comprobados.

---

# 12. Posibles mejoras

Como mejoras futuras del proyecto se pueden realizar las siguientes acciones:

- Revisar el cableado correspondiente a los LEDs.
- Comprobar nuevamente las resistencias utilizadas en las salidas.
- Verificar la referencia común de GND.
- Revisar la correspondencia entre las direcciones de OpenPLC y los pines físicos del Arduino.
- Validar nuevamente H1-H5 mediante hardware.
- Reemplazar los switches por sensores de nivel reales en una implementación industrial.

---

# 13. Conclusiones

El proyecto permitió diseñar un sistema de monitoreo de nivel utilizando lógica combinacional y tres señales digitales.

A partir de las señales B1, B2 y B3 fue posible identificar los estados de tanque vacío, nivel bajo, nivel correcto y nivel alto.

También se implementó una condición de seguridad mediante H5 para detectar combinaciones incoherentes entre los sensores.

La implementación realizada en CODESYS permitió validar completamente la tabla de verdad y desarrollar una HMI desde la cual fue posible controlar y visualizar el sistema.

La misma lógica fue posteriormente reproducida en OpenPLC utilizando Ladder Diagram.

Durante la integración con Arduino UNO se comprobó correctamente el funcionamiento de las entradas físicas START, STOP, B1, B2 y B3.

La etapa de visualización física mediante LEDs presentó un inconveniente durante las pruebas, por lo cual las salidas físicas quedaron pendientes de una validación completa.

A pesar de esta limitación, el proyecto permitió integrar diseño lógico, programación PLC, simulación, HMI y hardware dentro de una misma solución de automatización.

---

# 14. Evidencias y entrega

Para la entrega del proyecto se incluyen:

- Proyecto de CODESYS.
- HMI desarrollada en CODESYS.
- Proyecto Ladder desarrollado en OpenPLC.
- Montaje físico con Arduino UNO.
- Documentación mediante esta Wiki.
- Video de demostración.

## Estructura general de archivos

```text
RA2.3-Automatizacion-Tanque/
│
├── CODESYS/
│   └── 2.3.project
│
├── OpenPLC/
│   └── Tanque/
│
├── Evidencias/
│   ├── CODESYS/
│   ├── OpenPLC/
│   └── Hardware/
│
└── README.md
```

---

# 15. Flujo general del sistema

```text
B1 ─┐
B2 ─┼──────────────┐
B3 ─┘              │
                   v
START ───────> LÓGICA DE CONTROL ──────> H1 - Nivel correcto
STOP  ───────>      RUN                > H2 - Nivel bajo
                                         H3 - Nivel alto
                                         H4 - Tanque vacío
                                         H5 - Error

                     |
                     v

          CODESYS + HMI
                |
                v
             OpenPLC
                |
                v
           Arduino UNO
```

---

# 16. Referencias

- Material de clase RA2.3 - PLC Programming - Ladder Logic.
- Documentación de CODESYS V3.5.
- Documentación de OpenPLC.
- Arduino UNO - documentación técnica.
- Universidad de La Sabana - Automatización Industrial.

---

## Estado final del proyecto

**CODESYS y HMI:** ✅ Funcionando

**Lógica combinacional:** ✅ Validada

**OpenPLC:** ✅ Implementado

**Entradas físicas con Arduino:** ✅ Detectadas

**Salidas físicas mediante LEDs:** ⚠️ Pendientes de corrección

**Wiki:** ✅ Documentada

**Video:** ⏳ Pendiente de entrega