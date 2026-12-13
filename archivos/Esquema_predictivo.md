# Esquema predictivo (T1)

**Proyecto:** Pronóstico espacialmente diferenciado de episodios críticos de MP2.5 en el Gran Concepción
**Tarea:** T1 · Definición del esquema predictivo
**Fecha:** 23 de noviembre de 2026 · **Última actualización:** 30 de noviembre de 2026
**Estado:** 🟡 En construcción: decisión por decisión

Las reglas del modelo se fijan **antes** de construir el dataset (T4), para que la comparación sea justa y no se use información del futuro sin querer.

| # | Decisión | Estado |
|---|---|---|
| 1 | ¿Qué se compara y qué se predice? | ✅ Definida |
| 2 | ¿Con qué promedio se define el episodio? | ⏳ |
| 3 | ¿Qué información puede usar el modelo? | 🟡 Variables definidas; falta el momento del clima (3b) |
| 4 | ¿Cómo se valida? | ⏳ |
| 5 | ¿Cómo se manejan los pocos episodios? | ⏳ |
| 6 | ¿Qué modelos? | ⏳ |
| 7 | ¿Se mantiene el nivel estación? | ⏳ |

---

## Plan de exploración de datos · `notebooks/04b_variables.ipynb`

Varias decisiones se responden **mirando los datos** antes de construir el dataset de modelado (`05_dataset.ipynb`, T4). Cada paso del notebook responde una pregunta concreta:

| Paso | Qué se hace | Responde | Estado |
|---|---|---|---|
| 1 | Pasar el dataset maestro de horario a **diario** y agregar el MP2.5 de **mañana** (t+1) y **pasado mañana** (t+2) | Base para los pasos siguientes | ✅ |
| 2 | **Matriz de correlación** (Spearman) entre todas las variables | **3a** · qué variables repiten información | ✅ |
| 3 | Correlación de cada variable con el MP2.5 de **mañana** y de **pasado mañana** | **3a** · qué variables sirven · **1** · cuánto se pierde de t+1 a t+2 | ⏳ |
| 4 | Comparar el clima de **hoy** contra el clima de **mañana** como predictor | **3b** · cuánto aporta conocer el clima de mañana | ⏳ |
| 5 | Comparar episodios con **promedio diario** vs. **móvil de 24 h** | **2** · qué promedio usar | ⏳ |
| 6 | Contar episodios **por año** y por unidad (cuenca, sub-zonas) | **4** · cómo separar entrenamiento y prueba · **5** · qué tan desbalanceado es | ⏳ |
| 7 | Repetir la correlación **por sub-zona** | **1** · qué variables podrían pesar en cada sub-zona | ⏳ |

Las decisiones **6** (qué modelos) y **7** (nivel estación) no salen de los datos: se toman con el equipo y el profesor guía.

---

## Decisión 1 · ¿Qué se compara y qué se predice?

### La comparación central

| | 🏛️ **Esquema actual** (lo más parecido a hoy) | 🗺️ **Esquema propuesto** |
|---|---|---|
| Unidad | **Cuenca** completa | **3 sub-zonas**: Norte industrial, Sur industrial, Valle y bahía |
| Estaciones | **6 públicas** (red oficial de episodios) | **18** (públicas y privadas) |
| Modelos | 1 | 3 (uno por sub-zona) |
| Meteorología | ✅ Sí | ✅ Sí |
| Qué se predice | MP2.5 de la cuenca: el **más alto entre las 6 públicas** | MP2.5 de cada sub-zona: el **más alto entre sus estaciones** |

### Qué se predice

- **Variable:** concentración de MP2.5 (promedio de 24 h) en **t+1** (mañana) y **t+2** (pasado mañana).
- **De ahí sale el nivel**, con los umbrales del D.S. N°12/2011:

| MP2.5 (24 h) | Nivel |
|---|---|
| < 80 µg/m³ | Sin episodio |
| 80 – 109 | 🟡 Alerta |
| 110 – 169 | 🟠 Preemergencia |
| ≥ 170 | 🔴 Emergencia |

> Si se predice la concentración (regresión) o directamente el nivel (clasificación) se decide junto con los modelos (decisión 6). En ambos casos la evaluación revisa **qué tan bien se detectan los episodios**.

### Qué variables pesan en cada sub-zona

Un aporte central del esquema propuesto: con **un modelo por sub-zona** se puede ver **qué variables explican los episodios en cada una**. Lo esperable según el estudio de sub-zonas:

| Sub-zona | Qué podría pesar más |
|---|---|
| 🔵 Norte industrial | Acumulación nocturna, calma del viento |
| 🟠 Sur industrial | Dirección del viento (plumas industriales), menos la hora del día |
| 🟢 Valle y bahía | Temperatura y hora (calefacción a leña) |

Esto favorece modelos **interpretables** (caja blanca), como pidió el profesor guía.

### Una precaución sobre la comparación

Los dos esquemas difieren en **dos cosas a la vez**: la división del territorio (cuenca vs. sub-zonas) y las estaciones (6 vs. 18). Si el propuesto gana, no se sabría si es por **dividir** o por **usar más estaciones**.

Para separarlo se puede agregar un esquema intermedio de control:

| Esquema de control | Unidad | Estaciones | Qué permite saber |
|---|---|---|---|
| Cuenca con 18 estaciones | Cuenca | 18 | Cuánto aporta **sumar estaciones** sin dividir |

> Pendiente de confirmar con el equipo.

---

## Decisión 3 · ¿Qué información puede usar el modelo?

### 3a · Qué variables (✅ definido)

Con modelos interpretables conviene **pocas variables y sin repetir información**: si dos variables dicen lo mismo, el modelo no sabe a cuál darle el peso y la interpretación se enreda.

**Variables base (~10):**

| Grupo | Variables | Por qué |
|---|---|---|
| Historia | MP2.5 de ayer y de anteayer | Lo de ayer es el mejor indicador de lo de mañana |
| Clima | Altura de capa límite | **La más importante**: capa baja = el aire no se mezcla |
| | Temperatura | Frío → más leña e inversión térmica |
| | Viento: velocidad + componentes `viento_u`, `viento_v` | Calma → acumulación; dirección → plumas industriales (clave en el Sur) |
| | Humedad relativa | Favorece la formación de partículas finas |
| | Precipitación | La lluvia "lava" el aire |
| Calendario | Mes o temporada GEC; día de la semana | Ciclo anual y diferencia entre días hábiles y fin de semana |

**Columnas del dataset maestro que no se usan como variables:**

| Columna | Motivo |
|---|---|
| `timestamp`, `estacion`, `comuna` | Identificación |
| `anio` | Solo para separar entrenamiento y prueba (como variable, el modelo aprendería "qué año es") |
| `nox` | Es NO + NO2: repetida |
| `dew_point_2m` | Se calcula con temperatura y humedad: repetida |
| `wind_speed_100m` | Casi igual a la de 10 m |
| `wind_direction_10m` | Reemplazada por `viento_u` y `viento_v` (en grados, 359° y 1° parecen opuestos) |

**Opcionales (a evaluar):**

| Columna | Condición |
|---|---|
| `mp10` | Muy parecido al MP2.5; aporta poco |
| `co`, `no`, `no2`, `so2`, `o3` | Podrían delatar fuentes (CO → leña, SO2 → industria), pero varias estaciones no los miden |
| `surface_pressure` | Se superpone con la capa límite |
| `cloud_cover` **o** `shortwave_radiation` | Una de las dos: ambas indican cielo despejado |
| `proxy_estancamiento`, `proxy_inversion` | Usar **estas o sus componentes**, no ambas |

> **En la T4:** los datos son horarios y el modelo es diario. Cada variable se resume a un valor por día (ej. capa límite **mínima** nocturna, temperatura **mínima**, viento **promedio**).

### Resultado del paso 2 · Matriz de correlación (30-nov-2026)

Figura: `data/imagen_mapas/t1b_1_matriz_correlacion.png` · Spearman · temporada abril–septiembre · todas las estaciones.

**Variables que repiten información (|correlación| ≥ 0,7):**

| Par | Correlación | Se queda | Sale |
|---|---|---|---|
| Viento a 10 m ↔ viento a 100 m | 1,0 | 10 m | 100 m |
| Temperatura ↔ punto de rocío | 0,9 | Temperatura | Punto de rocío |
| MP2.5 ↔ MP10 | 0,9 | MP2.5 | MP10 |
| NO, NO2 ↔ NOx | 0,9 | (opcionales) | NOx |
| **Capa límite ↔ velocidad del viento** | **0,8** | Capa límite | Viento (velocidad) pasa a opcional |
| Nubosidad ↔ radiación | −0,7 | Una de las dos | La otra |

**Relación con el MP2.5 de mañana:**

| Variable (de hoy) | Correlación con MP2.5 de mañana |
|---|---|
| **MP2.5** | **+0,7** |
| MP10 / CO | +0,6 / +0,4 (repiten la señal del MP2.5) |
| Capa límite / temperatura | −0,3 |
| Humedad / lluvia / viento | −0,2 |
| Viento norte-sur (`viento_v`) / presión | +0,2 |
| `proxy_estancamiento` / `proxy_inversion` | **0,0** |

**Hallazgos:**
1. **La persistencia domina:** el MP2.5 de hoy es, por lejos, el mejor predictor del de mañana (0,7). Todo modelo debe compararse contra la referencia **"mañana igual que hoy"**.
2. **El clima de hoy se relaciona débilmente con el MP2.5 de mañana** (|0,2–0,3|). Falta ver el clima **de mañana** (paso 4) y las combinaciones (calma + frío + capa baja), que la correlación no capta.
3. **Los proxies de estancamiento e inversión no tienen relación con el MP2.5 (0,0):** su definición en `meteo.py` no captura lo que pretende. Se revisan o se descartan.
4. **Capa límite y viento dicen casi lo mismo** en los datos de Open-Meteo: en un modelo interpretable basta con la capa límite.

**Lista de variables actualizada (para `05_dataset.ipynb`):**

| | Variables |
|---|---|
| ✅ **Base** | MP2.5 de hoy y de ayer · capa límite · temperatura · humedad · lluvia · `viento_u` · `viento_v` · mes / temporada GEC · día de la semana |
| ⚠️ Opcionales | Velocidad del viento · presión · nubosidad **o** radiación · CO, NO, NO2, SO2 (solo estaciones que los miden) |
| ❌ Fuera | Viento a 100 m · punto de rocío · MP10 · NOx · proxies (hasta revisarlos) · `anio` |

### Checklist para la creación del dataset (05)

- [ ] Promedio diario **con la regla de ≥ 18 horas válidas** (en la exploración se usó el promedio simple).
- [ ] Variables de la lista **Base**; las opcionales en columnas aparte para probarlas después.
- [ ] Resumen diario pensado para cada variable (ej. capa límite **mínima**, temperatura **mínima**, lluvia **acumulada**), no solo el promedio.
- [ ] Columna de referencia **"persistencia"** (MP2.5 de hoy como predicción de mañana) para comparar todos los modelos.
- [ ] Revisar o descartar `proxy_estancamiento` y `proxy_inversion`.

### 3b · ¿El clima de qué día? (⏳ por decidir)

Para predecir el MP2.5 de **mañana**, el modelo necesita el clima de **mañana**, que en la vida real todavía no ocurrió.

| Opción | Qué clima usa | Lo que representa | Problema |
|---|---|---|---|
| **A · Solo hasta hoy** | Clima observado hasta el día t | Un sistema sin pronóstico del tiempo | Rinde menos: no sabe si mañana viene calma o lluvia |
| **B · Clima real de mañana** | Clima observado en t+1 y t+2 | Un sistema con un **pronóstico del tiempo perfecto** | Sobreestima lo que se lograría en la práctica |
| **C · Ambas** | A como resultado principal, B como techo | Rango entre lo realista y lo ideal | Duplica los entrenamientos |

**Propuesta:** C. A es el resultado realista y B muestra **cuánto ganaría la gestión con un buen pronóstico meteorológico**. La diferencia entre ambos es en sí un resultado.