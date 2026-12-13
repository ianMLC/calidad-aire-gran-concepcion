# Registro de decisiones: esquema predictivo y sub-zonas (T1)

**Proyecto:** Predicción de episodios críticos de MP2.5 en el Gran Concepción
**Fecha:** 16 de noviembre de 2026 · **Última actualización:** 23 de noviembre de 2026
**Tarea de la Carta Gantt:** T1 (Definición del esquema predictivo y de las sub-zonas)
**Estado:** 🟡 Validación con datos hecha (sección 6). Propuesta: 3 sub-zonas (Norte industrial, Sur industrial, Valle y bahía). Pendiente decisión del equipo

---

## ⭐ Resumen: cómo quedan las sub-zonas

**3 sub-zonas para modelar** (propuesta C, respaldada por datos; detalle en la sección 6):

| Sub-zona | Comunas | Estaciones | Episodios ≥ 80 | Tipo de contaminación |
|---|---|---|---|---|
| 🏭 **Norte industrial** | Talcahuano, Hualpén, San Pedro de la Paz* | 7 | 546 | Alta; se acumula de noche |
| 🏭 **Sur industrial** | Coronel, Lota | 7 | 271 | Industrial; cada estación por su lado |
| 🏙️ **Valle y bahía** | Concepción, Chiguayante, Hualqui, Tomé, Penco* | 4 | 43 | Residencial (leña); baja |

\* Sin estación: se asignan solo para el mapa y el conteo de población (no entran al modelo).

> 📍 **Nota sobre Tomé-Penco:** tiene **clima propio**, pero su única estación se comporta igual que el valle (tiempo, intensidad y forma del día). Se identifica como **zona con monitoreo insuficiente**, con la recomendación de medir en Penco/Lirquén.

**¿Por qué estas 3?** Se combinaron tres miradas sobre los datos de MP2.5:

| Mirada | Qué separa |
|---|---|
| ⏱️ **Tiempo** (dendrograma) | El **Sur** se comporta distinto del resto |
| 📊 **Intensidad** (episodios) | El **Norte** tiene 14 veces más episodios que el valle, aunque se muevan los mismos días |
| 🕐 **Forma del día** | Confirma: Sur industrial (curva plana), Valle y Tomé residencial (pico a las 20–21 h) |

**Niveles que compara la tesis:**

| Nivel | Modelos |
|---|---|
| 1 · Cuenca | 1 |
| 2 · Sub-zona | **3** (las de la tabla) |
| 3 · Estación | Las estaciones con ≥ 20 episodios (hoy 9) |

**Comparación adicional (T8):** las **4 zonas a priori** (Norte, Sur, Valle, Bahía norte) como análisis de sensibilidad: ¿rinde mejor dividir por geografía o por comportamiento?

**Estado:** propuesta lista; falta la confirmación del equipo y actualizar `SUBZONAS` en `config.py` (hoy tiene las 4 zonas a priori).

---

## 1. La pregunta de la tesis

> ¿Un único modelo para toda la cuenca, como el que usa hoy la autoridad, **esconde episodios locales** que modelos por sub-zona o por estación sí podrían anticipar?

Para responderla se comparan modelos a distinta escala espacial **contra los mismos objetivos**.

---

## 2. Divisiones consideradas

| División | Qué es | Decisión | Por qué |
|---|---|---|---|
| **Cuenca** | Un solo modelo para toda la zona saturada | ✅ Se usa (nivel 1) | Es la línea base y equivale a cómo gestiona hoy la autoridad |
| **Sub-zonas** | Grupos de estaciones que se comportan parecido | ✅ Se usa (nivel 2) | Es el aporte central de la tesis |
| **Estación** | Un modelo por estación | ✅ Se usa (nivel 3), solo si tiene suficientes episodios | Máximo detalle local |
| **Comuna** | División administrativa | ❌ Se descarta | La contaminación no respeta límites comunales, y como la mayoría de las comunas tiene 1 estación, termina siendo igual al nivel estación |
| **Climatológica** | Agrupar por clima | ➡️ Se usa como **evidencia** para definir las sub-zonas, no como un nivel aparte | Ver sección 3 |

---

## 3. ¿Qué significa "comportarse parecido"?

Dos estaciones pertenecen a la misma sub-zona si **su contaminación sube y baja los mismos días**. No basta con que estén cerca, ni con que estén en la misma comuna.

Se revisa con **dos miradas**, una sobre el efecto y otra sobre la causa:

| Mirada | Pregunta | Cómo se mide | Fuente |
|---|---|---|---|
| 🌫️ **Contaminación** (efecto) | ¿Tienen episodios los mismos días? | Correlación del MP2.5 diario entre estaciones + agrupamiento jerárquico (dendrograma) + coincidencia de días con episodio | `dataset_limpio.parquet` |
| 🌬️ **Clima** (causa) | ¿Reciben el mismo clima? | Celda meteorológica compartida y correlación de viento | Informe de resolución (T3) |

```mermaid
flowchart LR
    A["🌫️ MP2.5 diario<br/>¿suben y bajan juntas?"] --> C{"¿Coinciden<br/>las dos miradas?"}
    B["🌬️ Clima (T3)<br/>¿comparten celda y viento?"] --> C
    C -- Sí --> D["✅ Sub-zona sólida"]
    C -- No --> E["⚠️ Revisar: fuente local<br/>(ej. una industria) o<br/>clima distinto"]
```

**Interpretación:**
- **Las dos miradas coinciden:** la sub-zona queda bien justificada.
- **Mismo clima pero contaminación distinta:** probablemente hay una **fuente local**, como una industria cercana. Es un hallazgo interesante para la tesis.
- **Clima distinto pero contaminación parecida:** puede haber transporte de contaminación entre zonas.

### Lo que ya sabemos por el lado del clima (T3)

Las 18 estaciones caen en 7 celdas meteorológicas:

| Celda | Estaciones | Sub-zona a priori |
|---|---|---|
| 1 | Lota rural, Lota urbana | Coronel-Lota |
| 2 | Cerro Merquín, Coronel Norte, Lagunillas, Escuadrón ENEL, Escuadrón ENESA | Coronel-Lota |
| 3 | Punteras | Valle |
| 4 | Hualqui | Valle |
| 5 | JUNJI, Bocatoma, ENAP Price, Kingston College | Talcahuano-Hualpén + Valle |
| 6 | San Vicente, Inpesca, Indura, Nueva Libertad | Talcahuano-Hualpén |
| 7 | Liceo Polivalente | **Tomé (sin sub-zona a priori)** |

Falta la mirada de la contaminación (sección 6).

---

## 4. Propuesta: 3 niveles de modelo

```
Nivel 1  CUENCA       → 1 modelo
Nivel 2  SUB-ZONAS    → 3-4 modelos (definidas con la sección 3)
Nivel 3  ESTACIÓN     → 1 modelo por estación con suficientes episodios
```

### Opciones de sub-zonas previas a la validación

> ⚠️ **Reemplazado:** esta era la propuesta antes de validar con datos. La propuesta vigente está en el **Resumen** del inicio y en la sección 6.

| | Opción 1 · Original (3) | ⭐ Opción 2 · Recomendada (4) | Opción 3 · Fina (5) |
|---|---|---|---|
| **Sur industrial** | Coronel + Lota (7) | Coronel + Lota (7) | Coronel (5) |
| | | | Lota (2) |
| **Norte industrial-portuario** | Talcahuano + Hualpén (7) | Talcahuano + Hualpén (7) | Talcahuano + Hualpén (7) |
| **Valle urbano** | Concepción + Chiguayante + Hualqui (3) | Concepción + Chiguayante + Hualqui (3) | Concepción + Chiguayante + Hualqui (3) |
| **Bahía norte** | – (Tomé fuera) | Tomé (1) | Tomé (1) |
| **Ventaja** | Es la del anteproyecto | Cubre las 6 públicas; Tomé tiene clima propio (celda 7) | Calza con las celdas de clima (Lota en celda 1, Coronel en celda 2) |
| **Desventaja** | Tomé, que es estación oficial, queda sin sub-zona | "Bahía norte" tiene 1 sola estación (sub-zona = estación) | Lota con 2 estaciones y baja cobertura (63–66%): pocos episodios |

**Recomendación (previa a la validación):** usar la **opción 2 como hipótesis de trabajo** y dejar la opción 3 como **análisis de sensibilidad** en T8. El agrupamiento por contaminación (sección 6) dirá si se confirma.

```
            OPCIÓN 2 (4 sub-zonas)

   🏖️ Bahía norte ········ Tomé
   🏭 Norte industrial ··· Talcahuano · Hualpén
   🏙️ Valle urbano ······· Concepción · Chiguayante · Hualqui
   🏭 Sur industrial ····· Coronel · Lota
```

### Asignación de las comunas sin estación

San Pedro de la Paz y Penco no tienen estación, así que **no entran al modelo**. Se les asigna sub-zona solo para **representarlas** (mapa, panel, población expuesta).

**Criterio:** el clima más parecido. Primero se probó con la **celda** de Open-Meteo, pero resultó insuficiente: dos celdas vecinas pueden tener un clima casi igual, y una comuna grande puede abarcar varias celdas. Por eso se usó la **correlación horaria del viento en 2024** (la variable que más distingue zonas, sección 3) entre cada punto y una estación representativa de cada celda.

| Punto | Celda Open-Meteo | Viento más parecido (correlación) | 2° | 3° | Sub-zona asignada |
|---|---|---|---|---|---|
| San Pedro centro (-36,843; -73,108) | 5 (la de Hualpén y Kingston) | ENAP Price · Norte (**1,000**) | San Vicente · Norte (0,972) | Cerro Merquín · Sur (0,940) | 🏭 **Norte industrial** |
| San Pedro sur (-36,890; -73,120) | – | ENAP Price · Norte (**0,972**) | Punteras · Valle (0,968) | Cerro Merquín · Sur (0,942) | 🏭 **Norte industrial** |
| Penco (-36,740; -72,995) | Propia (8, sin estación) | Liceo Polivalente · Bahía (**0,939**) | Punteras · Valle (0,920) | ENAP Price · Norte (0,896) | 🏖️ **Bahía norte** |

**Lectura:**
- **San Pedro de la Paz** se parece más al Norte industrial, en el centro y también en el sur. Contra lo que se esperaba, **no se parece más a Coronel** (Cerro Merquín aparece 3°). En el sur la diferencia con el Valle es mínima (0,972 vs 0,968).
- **Penco** se parece más a **Tomé**. Por cercanía habría ido al Valle (Kingston College a 7 km vs. Tomé a ~16 km), pero el viento lo acerca a la bahía. Se confirma la intuición geográfica.

> 💡 **Lección metodológica:** la celda de la grilla dice de dónde sale el dato, no cuánto se parece al vecino. Para comparar climas hay que **correlacionar las series**.

### Verificación de San Pedro de la Paz (18-nov-2026)

San Pedro queda entre dos estaciones: **Bocatoma** (Hualpén, al norte, cruzando el río Biobío) y **Escuadrón ENESA** (Coronel, en su límite sur). Se revisó con dos miradas: el **clima** decide a cuál de las dos se parece San Pedro, y la **contaminación** dice cuánto importa esa decisión.

```
CLIMA → ¿a cuál estación se parece San Pedro?  →  esa estación la "representa"  →  San Pedro entra en su zona
CONTAMINACIÓN → ¿se comportan distinto las dos orillas?  →  ¿cuánto pesa la decisión?
```

#### 1. Clima (Open-Meteo, horario, abril–septiembre 2023–2024)

| Variable | Corr. con Hualpén (Bocatoma) | Corr. con Coronel (Esc. ENESA) | Dif. media Hualpén | Dif. media Coronel | Gana |
|---|---|---|---|---|---|
| Temperatura | **0,990** | 0,958 | **0,46 °C** | 0,92 °C | 🏭 Hualpén |
| Humedad relativa | **0,970** | 0,782 | **2,1 %** | 4,9 % | 🏭 Hualpén |
| Viento | **0,982** | 0,946 | **1,4 km/h** | 2,2 km/h | 🏭 Hualpén |
| Altura capa límite | 0,986 | **0,991** | 42 m | **9 m** | 🏭 Coronel |

*Punto evaluado: San Pedro **sur** (-36,890; -73,120). El centro de San Pedro cae en la misma celda que Bocatoma (celda 5) y da 1,000 por construcción, así que no se usa como evidencia.*

**Resultado:** incluso en su parte sur, la más cercana a Coronel, San Pedro se parece más al clima de **Hualpén** en 3 de 4 variables. La diferencia más clara es la humedad (0,97 vs. 0,78). Solo la capa límite queda levemente más cerca de Coronel, pero con correlación sobre 0,98 en ambos casos.

#### 2. Contaminación (MP2.5 diario, 1.504 días con dato en ambas)

| | Bocatoma | Escuadrón ENESA |
|---|---|---|
| Promedio MP2.5 | 12,8 µg/m³ | 13,4 µg/m³ |
| Días con episodio (≥ 80) | 1 | 5 |
| Episodio el mismo día en ambas | 0 | 0 |
| Correlación entre ambas | **0,13** | |
| Correlación con su propia zona | **0,81–0,88** (JUNJI, ENAP Price) | **0,23–0,34** (Escuadrón ENEL, Coronel Norte, Cerro Merquín) |

**Lectura:**
- **Las dos orillas de San Pedro se comportan muy distinto** (correlación 0,13): la decisión sí importa.
- **Bocatoma representa bien a su zona:** se mueve junto con las otras estaciones de Hualpén.
- ⚠️ **Escuadrón ENESA no se parece a nadie**, ni siquiera a las demás estaciones de Coronel. Esto sugiere una **fuente local** (está orientada a medir una instalación industrial) o algún **problema de datos**. Hay que revisarla en el agrupamiento por contaminación (sección 6).
- Ambos bordes de San Pedro tienen **niveles bajos** y casi sin episodios.

#### Decisión

✅ **San Pedro de la Paz se mantiene en el Norte industrial.** El clima lo acerca a Hualpén incluso en su parte sur, y la estación del lado de Coronel (Escuadrón ENESA) ni siquiera representa bien a su propia zona.

> ⚠️ Limitación: el clima viene de un modelo de ~9 km y San Pedro no tiene medición de MP2.5. La asignación sigue siendo **representativa, no medida**.

### Sub-zonas con todas las comunas (opción de 4 zonas, previa a la validación)

| Sub-zona | Comunas | Estaciones | Públicas | Población |
|---|---|---|---|---|
| 🏭 Sur industrial | Coronel, Lota | 7 | 1 | 163.628 |
| 🏭 Norte industrial | Talcahuano, Hualpén, San Pedro de la Paz* | 7 | 1 | 386.045 |
| 🏙️ Valle urbano | Concepción, Chiguayante, Hualqui | 3 | 3 | 341.992 |
| 🏖️ Bahía norte | Tomé, Penco* | 1 | 1 | 105.878 |
| **Total** | **10 comunas** | **18** | **6** | **997.543** |

\* Sin estación: asignación representativa, no medida.

Mapa: `extras/mapa_3d_subzonas.ipynb` → `data/imagen_mapas/mapa_3d_subzonas.html`.

> ⚠️ **Desbalance:** el Valle urbano tiene el 34% de la población pero solo 3 estaciones; Bahía norte tiene 1 sola estación (sub-zona = estación).

**Qué mirar en los datos para confirmarla:**
- ¿**Kingston College** (Concepción) se agrupa con el valle o con Hualpén? Comparte celda de clima con las estaciones ENAP de Hualpén.
- ¿**Hualqui** se comporta como el resto del valle? Está más al interior y tiene celda propia.
- ¿**Lota** se separa de Coronel? Si sí, la opción 3 gana fuerza.
- ¿**Nueva Libertad** (CAP) se comporta como Talcahuano o como una fuente propia?

---

## 5. Cómo se comparan los niveles

Todos los niveles se evalúan **contra los mismos dos objetivos**, para que la comparación sea justa:

| Objetivo | Pregunta | Cómo se evalúa a los niveles 2 y 3 |
|---|---|---|
| **A. Episodio oficial** | ¿Alguna de las 6 estaciones públicas supera 80 µg/m³? | Se toma la peor predicción entre sub-zonas o estaciones |
| **B. Episodio local** | ¿Hay episodio en esta zona aunque el modelo de cuenca no lo vea? | Directo, por zona. Es la **"brecha"** de la T9 |

### Qué estaciones alimenta cada nivel

| Nivel | Estaciones | Motivo |
|---|---|---|
| 1 · Cuenca | **6 públicas** (análisis complementario con las 18) | Igual que la declaración oficial |
| 2 · Sub-zona | **18** | Con solo públicas, cada sub-zona tendría 1–2 estaciones y muy pocos episodios |
| 3 · Estación | **18**, solo las que superen `MIN_POSITIVOS_MODELO_LOCAL` | Un modelo sin episodios suficientes no aprende |

> ⚠️ El 83% de los días-estación críticos están en estaciones **privadas**. Si los niveles 2 y 3 usaran solo públicas, probablemente no tendrían episodios suficientes para entrenar.

---

## 6. Validación con datos de contaminación (23-nov-2026)

Notebook: `notebooks/04_subzonas.ipynb` (solo lee `dataset_limpio.parquet`).

**Método:** MP2.5 diario por estación (≥ 18 h válidas, 2017–2026) → log → **anomalía** respecto del promedio mensual de cada estación (para que el invierno no infle la correlación) → correlación entre las 18 estaciones (pares con ≥ 365 días en común) → distancia = 1 − correlación → agrupamiento jerárquico (enlace promedio).

Figuras: `data/imagen_mapas/t1_dendrograma.png` y `t1_correlaciones.png`.

### Correlación dentro de cada sub-zona vs. con el resto

| Sub-zona propuesta | Estaciones | Corr. dentro | Corr. con el resto | Lectura |
|---|---|---|---|---|
| Norte industrial | 7 | **0,69** | 0,50 | ✅ Coherente |
| Valle urbano | 3 | **0,70** | 0,57 | ✅ Coherente, pero parecida al resto |
| Bahía norte | 1 | – | 0,59 | Tomé se parece al resto de la cuenca |
| **Sur industrial** | 7 | **0,49** | **0,47** | ❌ **No es homogénea**: sus estaciones se parecen entre sí igual que al resto |

### Grupos que forman los datos

| Corte | Centro-norte (Norte + Valle + Bahía, 11 est.) | Sur industrial (7 est.) |
|---|---|---|
| 4 grupos | **1 solo grupo** | 3 grupos: Escuadrón ENEL + ENESA · Cerro Merquín + Coronel Norte + Lagunillas + Lota urbana · Lota rural |
| 5 grupos | **1 solo grupo** | 4 grupos: las dos Escuadrón se separan entre sí |
| 6 grupos | 1 grupo + 1 estación del Norte que se separa sola | 4 grupos |

```mermaid
flowchart TB
    T["18 estaciones"] --> CN["🏙️ CENTRO-NORTE · 11 estaciones<br/>Talcahuano · Hualpén · Concepción<br/>Chiguayante · Hualqui · Tomé<br/><i>se mueven juntas: contaminación regional</i>"]
    T --> S["🏭 SUR · 7 estaciones<br/><i>heterogéneo: contaminación local</i>"]
    S --> S1["Coronel centro + Lota urbana<br/>Cerro Merquín · Coronel Norte · Lagunillas · Lota urbana"]
    S --> S2["Escuadrón ENEL"]
    S --> S3["Escuadrón ENESA"]
    S --> S4["Lota rural<br/>(cobertura 63%)"]
```

### Interpretación

1. **El centro-norte tiene contaminación regional.** Las 11 estaciones de Talcahuano, Hualpén, Concepción, Chiguayante, Hualqui y Tomé suben y bajan juntas, incluso pidiendo 6 grupos: **los datos no separan Norte industrial de Valle urbano ni de Bahía norte.** Es coherente con episodios dominados por fuentes de toda la ciudad (calefacción a leña) y por el estancamiento del aire.
2. **El sur tiene contaminación local.** Las estaciones de Coronel y Lota no forman un solo grupo: cada una está cerca de una fuente industrial distinta (termoeléctricas) y registra su propia pluma. Solo Coronel centro y Lota urbana se agrupan.
3. **Escuadrón ENESA y Escuadrón ENEL** quedan cada una por su cuenta: confirma lo visto en la verificación de San Pedro (ENESA no se parece a nadie).
4. **Lota rural** queda aislada; puede deberse a su baja cobertura (63%) o a que es rural.

> 💡 **Para la tesis:** el sur es justamente donde un modelo único de cuenca tiene más probabilidad de **esconder episodios locales**. El resultado respalda la pregunta de investigación y sugiere que, en el sur, los **modelos por estación** son los más relevantes.

### Opciones de sub-zonas tras la validación

| | A · A priori (4) | ⭐ B · Según los datos (2) |
|---|---|---|
| Sub-zonas | Sur industrial · Norte industrial · Valle urbano · Bahía norte | **Centro-norte** (11) · **Sur** (7) |
| Respaldo | Geografía y clima (T3) | Dendrograma de contaminación |
| Ventaja | Más detalle territorial; calza con el anteproyecto | Cada sub-zona agrupa estaciones que de verdad se mueven juntas (al menos en el centro-norte) |
| Desventaja | Norte, Valle y Bahía no se distinguen en los datos; Sur no es homogéneo | El Sur sigue siendo heterogéneo; menos detalle |

> ⚠️ La opción B deja el nivel de sub-zona casi igual a la cuenca (solo separa Coronel-Lota). Por eso se agregó la segunda mirada, de **intensidad**, que lleva a la opción C (abajo).
>
> Mientras se decide, `SUBZONAS` en `config.py` mantiene la opción A.

### Segunda mirada: intensidad (episodios por estación)

La correlación mide si las estaciones suben y bajan **los mismos días**, pero no **cuánto** suben. Como la tesis predice **superar 80 µg/m³**, también importa la intensidad.

| Sub-zona propuesta | Estación | Promedio | p95 | Días ≥ 50 | **Episodios ≥ 80** | % días |
|---|---|---|---|---|---|---|
| Norte industrial | JUNJI | 27,6 | 88,0 | 569 | **220** | 6,4 |
| | Inpesca | 21,6 | 78,1 | 433 | **165** | 4,6 |
| | Consultorio San Vicente 🏛️ | 19,5 | 61,4 | 282 | **81** | 2,3 |
| | Nueva Libertad | 21,5 | 60,1 | 278 | **71** | 2,0 |
| | Indura | 15,6 | 42,2 | 106 | 5 | 0,1 |
| | Bocatoma | 13,0 | 33,7 | 36 | 2 | 0,1 |
| | ENAP Price | 12,7 | 29,8 | 21 | 2 | 0,1 |
| Sur industrial | Coronel Norte | 30,9 | 96,5 | 392 | **183** | 7,8 |
| | Lagunillas ENEL | 22,1 | 57,4 | 151 | 27 | 1,6 |
| | Lota rural | 14,0 | 39,2 | 66 | 20 | 0,9 |
| | Lota urbana | 22,4 | 58,1 | 208 | 20 | 0,9 |
| | Cerro Merquín 🏛️ | 16,2 | 36,9 | 54 | 11 | 0,3 |
| | Escuadrón ENEL | 14,5 | 43,5 | 58 | 5 | 0,3 |
| | Escuadrón ENESA | 13,0 | 33,6 | 23 | 5 | 0,2 |
| Valle urbano | Hualqui 🏛️ | 21,0 | 54,5 | 247 | 26 | 0,7 |
| | Punteras 🏛️ | 16,2 | 45,2 | 123 | 8 | 0,2 |
| | Kingston College 🏛️ | 14,2 | 35,4 | 34 | 4 | 0,1 |
| Bahía norte | Liceo Polivalente 🏛️ | 14,9 | 38,5 | 53 | 5 | 0,1 |

🏛️ = pública. Días-estación con dato desde 2017; MP2.5 diario con ≥ 18 h válidas.

**Episodios por sub-zona (suma de días-estación ≥ 80):**

```
Norte industrial  ████████████████████████████████████████████████████▌ 546
Sur industrial    ██████████████████████████▉                           271
Valle urbano      ███▊                                                   38
Bahía norte       ▌                                                       5
```

**Lectura:**
1. **Norte industrial y Valle urbano se mueven los mismos días, pero con intensidades muy distintas:** 546 vs. 38 episodios. Comparten el *cuándo* (clima regional) pero no el *cuánto* (fuentes locales). **Se justifica separarlos.**
2. **Valle urbano y Bahía norte son parecidos en todo:** se mueven juntos y ambos tienen pocos episodios. Bahía norte, con 5 episodios, no puede sostener un modelo propio. **Se justifica unirlos.**
3. **Dentro del Norte industrial hay contraste:** el núcleo Talcahuano–JUNJI (JUNJI, Inpesca, San Vicente, Nueva Libertad) concentra casi todo; Indura, Bocatoma y ENAP Price casi no tienen episodios.
4. **En el sur, Coronel Norte concentra 183 de 271 episodios.** Las estaciones "sueltas" del dendrograma (Escuadrón ENEL, Escuadrón ENESA) tienen solo 5 episodios cada una: **no alcanzan para un modelo propio** y quedan cubiertas por el modelo de sub-zona.
5. **Entre las públicas**, San Vicente concentra 81 de 135 episodios: es la que más pesa en el episodio oficial.

### Propuesta resultante: C · 3 sub-zonas (tiempo + intensidad)

| Sub-zona | Comunas | Estaciones | Episodios | Respaldo |
|---|---|---|---|---|
| 🏭 **Norte industrial** | Talcahuano, Hualpén, San Pedro de la Paz* | 7 | 546 | Misma dinámica que el centro, pero **mucho más intensa** |
| 🏭 **Sur industrial** | Coronel, Lota | 7 | 271 | Dinámica **propia** (dendrograma) |
| 🏙️ **Valle y bahía** | Concepción, Chiguayante, Hualqui, Penco*, Tomé | 4 | 43 | Misma dinámica y **baja intensidad** |

\* Sin estación.

Es prácticamente la **propuesta original del anteproyecto** (Coronel-Lota, Talcahuano-Hualpén, valle), ahora **respaldada con datos** y con Tomé sumado al valle. Territorios continuos (Penco une Tomé con Concepción).

### Tercera mirada: forma del día (¿qué tipo de fuente?)

Perfil horario promedio del MP2.5 en temporada GEC (abril–septiembre), dividido por el promedio de cada estación para comparar la **forma**, no el nivel. La forma del día delata la fuente: la **calefacción a leña** marca un pico marcado al anochecer; las **fuentes industriales** emiten de forma más pareja. Figura: `data/imagen_mapas/t1_perfil_horario.png`.

| Sub-zona | Pico de la tarde | Forma | Lectura |
|---|---|---|---|
| 🏙️ Valle urbano | ~21 h, alto (×2,3) | Pico nocturno marcado | **Residencial (leña)** |
| 🏖️ Tomé | **~20 h**, alto (×2,3), baja rápido | Igual al valle, ~1 h antes | **Residencial (leña)** |
| 🏭 Norte industrial | **~22–23 h**, y sigue alto a medianoche | Pico tardío y persistente | Residencial + acumulación nocturna |
| 🏭 Sur industrial | ~21 h, **más bajo** (×1,7) | **Más plana**, más alta a media mañana | **Componente industrial continuo** |

**Lectura:**
- **Tomé se comporta como el valle:** en el dendrograma por forma del día, Liceo Polivalente se une primero con **Hualqui**. Su contaminación es típicamente residencial.
- **El Sur tiene una huella distinta:** la curva más plana es coherente con emisiones industriales que no dependen de la hora. Refuerza que es una sub-zona propia.
- **El Norte industrial acumula de noche:** su pico es más tardío y no baja hasta la madrugada.

### Tomé-Penco: balance de la evidencia

| Mirada | ¿Distinta del valle? | Evidencia |
|---|---|---|
| 🌬️ Clima | ✅ **Sí** | Celda meteorológica propia (Tomé: 7; Penco: otra propia); el viento de Penco se parece más al de Tomé (0,94) |
| ⏱️ Tiempo (dendrograma) | ❌ No | Se agrupa con el centro-norte. Correlación de Tomé con el valle: **0,69**, igual a la del valle consigo mismo (**0,70**). Estación más parecida: **Kingston College (0,79)** |
| 📊 Intensidad | ❌ No | 5 episodios en ~9,6 años (como el valle: baja) |
| 🕐 Forma del día | ❌ No | Perfil residencial, se une con Hualqui |
| 📍 Cobertura | ⚠️ Insuficiente | 1 estación para 2 comunas y 106 mil habitantes; **Penco sin estación** |

**Conclusión:** Tomé-Penco es una zona **climáticamente distinta**, pero la única estación disponible muestra una contaminación **igual a la del valle** (residencial, baja intensidad). Para **modelar** se une al valle (5 episodios no sostienen un modelo propio). Para el **mapa y las conclusiones** se identifica como zona con **monitoreo insuficiente**, con la recomendación de ampliar la medición (estación o sensores de bajo costo en Penco/Lirquén) para confirmar si es una sub-zona propia.

### Viabilidad de modelos por estación (nivel 3)

Con un umbral de **≥ 20 episodios** tendrían modelo propio 9 estaciones: JUNJI, Coronel Norte, Inpesca, San Vicente, Nueva Libertad, Lagunillas, Hualqui, Lota rural y Lota urbana. Las otras 9 tienen entre 2 y 11 episodios. El valor de `MIN_POSITIVOS_MODELO_LOCAL` se fija en el esquema predictivo, considerando que la validación walk-forward necesita episodios en cada año de prueba.

## 7. Análisis pendiente

- [x] **Agrupamiento por contaminación** (sección 6): el centro-norte forma un solo bloque; el sur es heterogéneo.
- [ ] Revisar **Escuadrón ENESA** y **Lota rural**: quedan aisladas en el dendrograma. ¿Fuente local o problema de datos?
- [ ] **Episodios por estación y por grupo:** días con MP2.5 ≥ 80, con 18 estaciones y con solo públicas. ¿Qué niveles son viables?
- [ ] Fijar `MIN_POSITIVOS_MODELO_LOCAL` (propuesta inicial: 20 episodios → 9 estaciones con modelo propio).

## 8. Decisiones pendientes con el equipo

- [ ] Aprobar los 3 niveles y descartar la división por comuna.
- [ ] Sub-zonas definitivas: **C · 3 sub-zonas (tiempo + intensidad)** como principal; A (4) y B (2) como sensibilidad.
- [ ] Tomé: sub-zona propia (Bahía norte, con Penco) o unida a otra.
- [x] Comunas sin estación: San Pedro de la Paz → Norte industrial (confirmado con 4 variables de clima y MP2.5 de los bordes); Penco → Bahía norte (por correlación de viento).
- [ ] Nivel 1 con 6 públicas (y 18 como complemento).
- [ ] Promedio diario o móvil de 24 h para definir el episodio.
- [ ] Agregar un modelo global agrupado como comparador extra.
- [ ] Esquema predictivo: qué información puede usar el modelo al momento de predecir (pregunta 2, pendiente).