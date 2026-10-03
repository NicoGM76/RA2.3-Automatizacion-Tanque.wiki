# RA2.3 - Automatización del monitoreo de nivel de un tanque

Proyecto individual de automatización industrial orientado al monitoreo del nivel de un tanque mediante lógica combinacional, CODESYS, OpenPLC y un prototipo físico basado en Arduino UNO.

El sistema utiliza tres señales digitales de nivel, **B1, B2 y B3**, para identificar diferentes estados del tanque. Dependiendo de la combinación de estas señales, el sistema determina si el tanque está vacío, tiene un nivel bajo, un nivel correcto, un nivel alto o presenta una combinación incoherente de sensores.

---

# 🎯 1. Objetivo general

Diseñar e implementar un sistema de automatización capaz de monitorear el nivel de un tanque mediante tres señales digitales, visualizar su comportamiento por medio de una HMI en CODESYS y reproducir la lógica mediante OpenPLC para su integración con hardware físico.

---

# ⚙️ 2. Variables del sistema

| Variable | Función |
|---|---|
| `START` | Habilita el funcionamiento del sistema |
| `STOP` | Deshabilita el sistema |
| `RUN` | Indica que el sistema está habilitado |
| `B1` | Sensor de nivel inferior |
| `B2` | Sensor de nivel medio |
| `B3` | Sensor de nivel superior |
| `H1` | Nivel correcto |
| `H2` | Nivel bajo |
| `H3` | Nivel alto |
| `H4` | Tanque vacío |
| `H5` | Error o incoherencia entre sensores |

---

# 🧠 3. Diseño del sistema

Los tres sensores se encuentran ubicados conceptualmente a diferentes alturas del tanque.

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

El sistema supone que el nivel del líquido aumenta desde la parte inferior hacia la parte superior.

Por esta razón, para que un estado sea coherente:

- B1 debe activarse antes que B2.
- B2 debe activarse antes que B3.
- Si B3 está activo, B1 y B2 también deberían estar activos.

Cuando esto no ocurre, se considera que existe una combinación incoherente de sensores y se activa la salida **H5**.

---

# 📊 4. Tabla de verdad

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

> **Importante:** la combinación `B1=0, B2=0, B3=0` representa un tanque vacío y no se considera una condición de error.

---

# 🔢 5. Ecuaciones lógicas

Todas las salidas dependen de la variable `RUN`.

```text
H1 = RUN AND B1 AND B2 AND NOT B3

H2 = RUN AND B1 AND NOT B2 AND NOT B3

H3 = RUN AND B1 AND B2 AND B3

H4 = RUN AND NOT B1 AND NOT B2 AND NOT B3

H5 = RUN AND ((B2 AND NOT B1) OR (B3 AND NOT B2))
```

La salida H5 agrupa las combinaciones donde un sensor superior se encuentra activo mientras un sensor inferior permanece desactivado.

---

# 🪜 6. Diseño Ladder

## START y STOP

La variable `RUN` funciona como memoria de habilitación.

```text
[ START ] ---------------------------- (SET RUN)

[ STOP  ] ---------------------------- (RESET RUN)
```

START habilita el sistema y STOP lo deshabilita.

---

## Salida H1 - Nivel correcto

```text
[RUN]--[B1]--[B2]--[/B3]---------------(H1)
```

---

## Salida H2 - Nivel bajo

```text
[RUN]--[B1]--[/B2]--[/B3]--------------(H2)
```

---

## Salida H3 - Nivel alto

```text
[RUN]--[B1]--[B2]--[B3]----------------(H3)
```

---

## Salida H4 - Tanque vacío

```text
[RUN]--[/B1]--[/B2]--[/B3]-------------(H4)
```

---

## Salida H5 - Error

```text
             +--[B2]--[/B1]--+
[RUN]--------|                |---------(H5)
             +--[B3]--[/B2]--+
```

Los contactos identificados mediante `/B1`, `/B2` o `/B3` representan condiciones negadas.

---

# 🖥️ 7. Implementación en CODESYS

La primera implementación y validación del sistema se realizó mediante CODESYS.

Se desarrolló un programa encargado de:

- Detectar START y STOP.
- Mantener el estado de RUN.
- Evaluar B1, B2 y B3.
- Activar H1, H2, H3, H4 o H5 según la combinación presente.

La lógica utilizada fue:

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

La lógica fue compilada y ejecutada correctamente.

---

# 🎛️ 8. HMI en CODESYS

Se desarrolló una interfaz HMI para facilitar la simulación del sistema.

La HMI contiene:

- Pulsador START.
- Pulsador STOP.
- Interruptor B1.
- Interruptor B2.
- Interruptor B3.
- Indicador RUN.
- Indicadores H1, H2, H3, H4 y H5.

La interfaz permite cambiar directamente las entradas y observar el estado producido por la lógica.

## Colores utilizados

| Indicador | Significado | Color |
|---|---|---|
| RUN | Sistema habilitado | Verde |
| H1 | Nivel correcto | Verde |
| H2 | Nivel bajo | Amarillo |
| H3 | Nivel alto | Rojo |
| H4 | Tanque vacío | Azul |
| H5 | Error | Gris |

---

# ✅ 9. Validación en CODESYS

Se probaron las ocho combinaciones posibles de las señales B1, B2 y B3.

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

También se verificó la lógica de habilitación.

| Acción | Resultado |
|---|---|
| Pulsar START | RUN pasa a TRUE |
| Soltar START | RUN permanece habilitado |
| Pulsar STOP | RUN pasa a FALSE |
| RUN = FALSE | H1, H2, H3, H4 y H5 permanecen apagadas |

Los resultados obtenidos coincidieron con la tabla de verdad diseñada.

---

# 🔧 10. Implementación en OpenPLC

Después de validar la lógica en CODESYS, el sistema fue reproducido en **OpenPLC Editor** utilizando Ladder Diagram.

## Direcciones utilizadas

| Variable | Dirección |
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

El programa Ladder mantiene la misma lógica utilizada durante la simulación realizada en CODESYS.

---

# 🔌 11. Montaje físico

Para la implementación física se utilizó un Arduino UNO conectado a una protoboard.

## Componentes utilizados

- 1 Arduino UNO.
- 1 protoboard.
- 2 pulsadores.
- 3 switches.
- 5 LEDs.
- 5 resistencias de 220 Ω.
- Resistencias de 10 kΩ.
- Cables jumper.
- Cable USB.

Los tres switches representan los sensores B1, B2 y B3.

Los dos pulsadores representan START y STOP.

Los LEDs representan las salidas H1, H2, H3, H4 y H5.

---

# 📍 12. Distribución de pines

| Pin Arduino | Elemento | Tipo |
|---|---|---|
| D2 | START | Entrada |
| D3 | STOP | Entrada |
| D4 | B1 | Entrada |
| D5 | B2 | Entrada |
| D6 | B3 | Entrada |
| D8 | H1 | Salida |
| D9 | H2 | Salida |
| D10 | H3 | Salida |
| D11 | H4 | Salida |
| D12 | H5 | Salida |

---

# 🔩 13. Circuito de entradas

Cada pulsador o switch utiliza una resistencia de 10 kΩ como pull-down.

```text
          +5V
           |
    [Switch/Pulsador]
           |
           +-----------> Entrada Arduino
           |
         [10 kΩ]
           |
          GND
```

Cuando el switch está abierto, la resistencia mantiene la entrada en nivel lógico 0.

Cuando se activa, la entrada recibe 5 V y cambia a nivel lógico 1.

---

# 💡 14. Circuito de salidas

Cada salida se representa mediante un LED conectado en serie con una resistencia de 220 Ω.

```text
Salida Arduino
      |
     LED
      |
    220 Ω
      |
     GND
```

La resistencia limita la corriente que circula por el LED.

---

# 🔄 15. Integración OpenPLC + Arduino

Durante las pruebas se logró establecer comunicación entre Arduino UNO y OpenPLC.

Los cambios producidos mediante los elementos físicos fueron detectados correctamente por las variables de entrada.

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

Las siguientes entradas pudieron ser detectadas:

- START.
- STOP.
- B1.
- B2.
- B3.

Esto permitió comprobar que la etapa de adquisición de señales físicas se encontraba operativa.

---

# ⚠️ 16. Estado de las salidas físicas

Durante la prueba del montaje se presentó un inconveniente con los LEDs correspondientes a H1, H2, H3, H4 y H5.

Aunque las entradas físicas fueron detectadas correctamente por OpenPLC, los LEDs no encendieron de la forma esperada.

Por esta razón, la validación física de las salidas quedó pendiente de corrección.

La lógica esperada para las salidas continúa siendo:

| B1 | B2 | B3 | H1 | H2 | H3 | H4 | H5 | Estado |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Tanque vacío |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | Nivel bajo |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | Nivel correcto |
| 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | Nivel alto |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | Error |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | Error |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | Error |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | Error |

---

# 🧪 17. Resultados obtenidos

| Elemento | Estado |
|---|---|
| Diseño lógico | ✅ Completado |
| Tabla de verdad | ✅ Validada |
| CODESYS | ✅ Funcionando |
| HMI | ✅ Funcionando |
| START en CODESYS | ✅ Validado |
| STOP en CODESYS | ✅ Validado |
| B1-B3 en CODESYS | ✅ Validados |
| H1-H5 en CODESYS | ✅ Validados |
| Ladder OpenPLC | ✅ Implementado |
| Arduino UNO reconocido | ✅ |
| START físico | ✅ Detectado |
| STOP físico | ✅ Detectado |
| B1 físico | ✅ Detectado |
| B2 físico | ✅ Detectado |
| B3 físico | ✅ Detectado |
| LEDs H1-H5 | ⚠️ Pendientes de corrección |

---

# 📈 18. Análisis de resultados

La simulación realizada en CODESYS permitió validar completamente la lógica combinacional propuesta.

Las ocho combinaciones posibles de los sensores generaron los estados esperados.

La HMI facilitó la modificación de las entradas y permitió visualizar rápidamente el comportamiento de RUN y de las salidas H1 a H5.

Posteriormente, la lógica fue reproducida mediante Ladder Diagram en OpenPLC.

La integración con Arduino UNO permitió comprobar físicamente la lectura de START, STOP, B1, B2 y B3.

La etapa de salidas presentó un inconveniente de implementación, ya que los LEDs no respondieron durante la prueba física.

Este inconveniente quedó localizado en la etapa de señalización del montaje y requiere una revisión adicional del cableado, las resistencias, el mapeo de pines o la configuración de las salidas.

---

# 🛠️ 19. Posibles mejoras

Como continuación del proyecto se propone:

- Revisar el cableado de los LEDs.
- Verificar la polaridad de cada LED.
- Revisar las resistencias de 220 Ω.
- Confirmar la referencia común de GND.
- Verificar nuevamente el mapeo de los pines de salida.
- Repetir las pruebas de H1 a H5 sobre hardware.
- Sustituir los switches por sensores reales de nivel.
- Utilizar indicadores industriales o una interfaz física más cercana a un proceso real.

---

# 📝 20. Conclusiones

El proyecto permitió desarrollar una solución de automatización para representar el monitoreo del nivel de un tanque mediante tres señales digitales.

La lógica diseñada permite identificar cuatro condiciones normales:

- Tanque vacío.
- Nivel bajo.
- Nivel correcto.
- Nivel alto.

También permite identificar combinaciones incoherentes mediante la salida H5.

La implementación realizada en CODESYS permitió comprobar correctamente la tabla de verdad y la lógica de funcionamiento del sistema.

La HMI permitió operar START, STOP, B1, B2 y B3 y observar visualmente las salidas correspondientes.

Posteriormente, la misma lógica fue reproducida mediante Ladder Diagram en OpenPLC.

Durante la integración con Arduino UNO se comprobaron correctamente las señales físicas correspondientes a START, STOP, B1, B2 y B3.

La etapa física de señalización mediante LEDs presentó un inconveniente y quedó pendiente de una validación completa.

A pesar de esta limitación, el proyecto permitió integrar conceptos de lógica combinacional, automatización, programación PLC, HMI, OpenPLC y hardware físico dentro de una misma solución.

---

# 📂 21. Evidencias y archivos

La documentación del proyecto incluye:

- Proyecto nativo de CODESYS.
- HMI desarrollada en CODESYS.
- Programa Ladder desarrollado en OpenPLC.
- Montaje físico con Arduino UNO.
- Tabla de verdad.
- Esquemas de conexión.
- Resultados de las pruebas.
- Wiki de documentación.

Una estructura posible de los archivos de entrega es:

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

# 🔁 22. Flujo general del proyecto

```text
B1 ─┐
B2 ─┼─────────────┐
B3 ─┘             │
                  v
START ──────> LÓGICA DE CONTROL
STOP  ──────>       RUN
                  |
                  +--------> H1 - Nivel correcto
                  +--------> H2 - Nivel bajo
                  +--------> H3 - Nivel alto
                  +--------> H4 - Tanque vacío
                  +--------> H5 - Error

                CODESYS
                  |
                  v
                 HMI
                  |
                  v
               OpenPLC
                  |
                  v
             Arduino UNO
```

---

# 📚 23. Referencias

- Material de clase RA2.3 - PLC Programming - Ladder Logic.
- Documentación oficial de CODESYS.
- Documentación de OpenPLC.
- Documentación técnica de Arduino UNO.
- Material académico de Automatización Industrial.

