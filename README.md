# 🖨️ 3DeditosSlicer // Suite Oficial de Slicing para Snapmaker U1

<p align="center">
  <img src="assets/logo.png" alt="3Deditos Logo" width="180"/>
</p>

> **Especialista:** **3DEDITOS** (Code-to-CAD, DfAM & Additive Manufacturing Specialist)  
> **Motor Base:** [Snapmaker Orca V2.4.1 Portable](https://github.com/Snapmaker/OrcaSlicer) (Upstream OrcaSlicer / AGPLv3)  
> **Hardware Objetivo:** **Snapmaker U1** CoreXY Toolchanger (4 Cabezales Autónomos SnapSwap™ — `270 × 270 × 270 mm`).

---

## 🎯 ¿Qué es 3DeditosSlicer?

Es la suite oficial de diseño DfAM, slicing y preparación de impresión para la **Snapmaker U1**, mantenida junto al agente especialista **3DEDITOS**.

> [!TIP]
> **Alcance Actual del Agente (End-to-End):** **3DEDITOS** cubre todo el flujo desde el diseño paramétrico hasta el `.3mf` listo para imprimir:
> * **Modelado Paramétrico (Code-to-CAD):** Generación de sólidos estancos (*manifold*) en Python (`OCP` / CadQuery / Build123d) y OpenSCAD, exportando **STEP**, **STL** y **3MF** multi-material nativos para Snapmaker U1.
> * **Pipeline Híbrido con IA 3D Local:** Integración con **TRELLIS.cpp CUDA (Trellis Studio)** para generar mallas `.glb` locales y ajustar tolerancias mecánicas en CAD.
> * **Empaquetado Automatizado `.3mf`:** Generación directa de placas listas para slicer (`Metadata/project_settings.config` + `model_settings.config`) con piezas orientadas planas en cama `270 × 270 mm`.
> * **Auditoría y Calibración DfAM:** Verificación de dimensiones, volumen, holguras de encastre (`0.2 mm`), soportes disímiles Zero-Gap (`PLA + PETG`), sobremoldeado `PETG + TPU 95A/90A`, mezcla óptica `Full Spectrum` y refuerzo de Prime Tower (`rib`).

---

## 🚀 Modos de Uso

### 1. Entorno Gráfico Completo (GUI)
Podés lanzar la interfaz visual completa de dos maneras:
* **Doble clic:** En [`3DeditosSlicer.bat`](3DeditosSlicer.bat).
* **Vía CLI pasando un modelo:**
  ```powershell
  python 3deditos_cli.py modelo.stl
  ```

---

### 2. Inspección Geométrica Headless por Consola
Para auditar dimensiones, volumen, manifold y cantidad de facetas antes de mandar a rebanar:
```powershell
python 3deditos_cli.py --info modelo.stl
```

**Salida instantánea del motor:**
```yaml
[modelo.stl]
size_x = 196.0 mm (Dentro del límite de 270 mm de la cama U1)
size_y = 126.0 mm
size_z = 45.0 mm
number_of_facets = 48
volume = 9,791.99 mm³
```

---

### 3. Listar Perfiles Oficiales 3DEDITOS
```powershell
python 3deditos_cli.py --presets
```

### 4. Escaneo de Radar & Watcher Diario con Fact-Check Científico
Monitorea en **frecuencia diaria** los upstream oficiales (GitHub releases de Snapmaker y Orca), filtra guías técnicas mediante un pipeline de verificación científica pre-ingesta y audita la seguridad física local de los 8 perfiles:
```powershell
python 3deditos_cli.py --radar
```
Consulte el reporte vivo en: [`docs/WATCHER_RADAR.md`](docs/WATCHER_RADAR.md)

---

## 🗂️ Catálogo de Producción & Proyectos `.3mf` (Ecosistema `3d/designs/`)

Las familias activas diseñadas y empaquetadas con **3DeditosSlicer** para Snapmaker U1 incluyen:

* **Adaptadores de Batería 18V/20V (8 modelos · 16 placas `.3mf` Standard & LVC):** Bosch→Makita, DeWalt→Einhell, DeWalt→Makita, Einhell→Makita, Makita→DeWalt, Milwaukee→DeWalt, Milwaukee→Makita y Stanley V20→Makita (ambas tapas planas en cama con perfil `0.20mm 3Deditos Mechanical`).
* **Ecosistema de Bobinas & Spool Racks:** Kit de Expansión compatible con Spool Holder Snapmaker, Rack Universal Regulable 4 Rollos (35–95 mm), Refill Spool 200 mm y tags identificatorios.
* **Robótica Bimaterial & Ingeniería Mecánica:** Dedos FinRay sobremoldeados (`PETG + TPU 96A`), pasacables FlexiLink, repuestos automotores y soportes de batería Stealth.
* **Concursos & Multi-Color Snapmaker U1:** Calendario Mecánico Perpetuo 2027, Posavasos Holiday 2027 y figuras articuladas Print-in-Place multi-cabezal.

---

## 📦 Perfiles de Proceso de Ingeniería Precalibrados

Todos los perfiles están inyectados nativamente en el motor (`resources/profiles/Snapmaker/process/`):

| Perfil | Aplicación Principal | Parámetros Clave |
| :--- | :--- | :--- |
| **`0.20mm 3Deditos Mechanical`** | Piezas técnicas, carcasas y montajes funcionales. | 4 perímetros de pared, Infill Gyroid 30%, Costura alineada, Compensación de agujeros XY +0.1 mm, Compensación pata de elefante 0.15 mm. |
| **`0.20mm 3Deditos Dissimilar Support PLA+PETG`** | Voladizos críticos y geometrías con soporte que requieren acabado espejo. | Contacto directo Zero-Gap (`Top Z = 0.0 mm`), 3 capas de interfaz continua `Rectilinear Interlaced`, sin luz de despegue. |
| **`0.20mm 3Deditos Overmold PETG+TPU`** | Piezas híbridas rígido + flexible (sellos, juntas estancas, bumpers). | Temperatura de cama optimizada a 70°C, Prime Tower con costillas internas de anclaje, velocidad inicial a 40 mm/s. Homologado para 0.4/0.6/0.8 mm. |
| **`0.20mm 3Deditos Kids Articulated 4Color`** | Juguetes articulados Print-in-Place y figuras multi-material. | Sin soportes en bisagras mecánicas, 6 capas de penetración de color en Z para erradicar sangrado de color (*color bleeding*). |
| **`0.20mm 3Deditos High-Temp Carbon Engineering`** | Compuestos reforzados con fibra (PA-CF, PET-CF, ABS-GF) de alta exigencia mecánica. | Enfriamiento fan al 10–20% para máxima adherencia Z, Infill Gyroid 35% isotrópico, Brim exterior 5 mm. Homologado para boquillas 0.4/0.6/0.8 mm. |
| **`0.28mm 3Deditos Ultra-Draft Fast Prototype`** | Prototipado veloz de volumen y encastres en 1/3 del tiempo. | Capa 0.28 mm, Infill Cross Hatch 12% (ahorro 55% filamento), 2 paredes, velocidad de relleno 240 mm/s High-Flow. |
| **`0.10mm 3Deditos Full Spectrum Color Mixing`** | Mezcla óptica virtual de color (CMYK+Blanco/Gris) con 4 bobinas base. | Penetración profunda (8 top / 6 bottom), capa 0.10 mm, velocidad exterior 60 mm/s para control óptico de translucidez, infill overlap 15%. |
| **`0.08mm 3Deditos Ultra-Detail Art & Miniatures`** | Litofanías de alta definición, miniaturas de colección y bustos. | Capa ultrafina 0.08 mm, costura biselada *Scarf Joint* invisible, retracción anti-stringing, velocidad exterior 40 mm/s. Homologado para 0.2/0.4 mm. |

---

## 🛡️ Filosofía de Seguridad: Human-in-the-Loop (Mandatorio)

En **3DeditosSlicer**, ningún agente de IA tiene autorización para ordenar la extrusión física sin confirmación humana explícita:
1. **El Agente Audita y Calibra:** 3DEDITOS calcula trayectorias, evalúa tolerancias mecánicas (`0.2 mm`), verifica límites de volumen y optimiza la Prime Tower.
2. **El Humano Autoriza y Ejecuta:** Antes de encender los motores y calentar la cama, el operador humano confirma:
   * Cama libre de residuos de impresiones anteriores.
   * Chapa adecuada instalada (PEI texturado o liso con desmoldante).
   * Coincidencia física entre los carretes en las bahías y la asignación digital de cabezales (`T0`..`T3`).
   * Cierre seguro del cerramiento y ventilación despejada.

---

## 🧠 Base de Conocimiento DfAM & Reglas de Taller Validadas

Para evitar mitos y garantizar resultados de grado industrial, la suite incorpora un compendio técnico riguroso contrastado con la física de polímeros y la ingeniería aditiva:
👉 **Consulte el manual completo en: [`docs/DFAM_ENGINEERING_RULES.md`](docs/DFAM_ENGINEERING_RULES.md)**

* **Limpieza de PEI:** Lavado exclusivo con agua tibia y detergente neutro sin glicerina para arrastre micelar de lípidos.
* **Hidrodinámica de 1ra Capa:** Extrusión al 125%–135% del diámetro de boquilla (0.50–0.52 mm en 0.40 mm) para anclaje térmico.
* **Límite Reológico por Caudal:** Tope volumétrico estricto ($Q_{\text{máx}} \text{ en } mm^3/s$) configurado por material.
* **Árbol de Decisión de Soportes:** *Tree supports* para orgánicos/salientes; *Rectilíneo continuo* obligatorio para losas planas.
* **Deshidratación de Polímeros:** Secado térmico activo previo obligatorio para TPU, PETG y PA/Nylon (mitigación de hidrólisis térmica).
* **Boquillas de Acero Endurecido:** Requeridas para filamentos Matte con carga mineral ($\text{CaCO}_3$) en uso intensivo y compuestos de fibra.

---

## 🛠️ Estructura del Repositorio

```
3DeditosSlicer/
├── 3DeditosSlicer.bat                         # Lanzador rápido de un clic
├── 3deditos_cli.py                            # Suite de automatización e inspección
├── bootstrap.py                               # Instalador rápido del runtime portable
├── validate_profile.py                        # Validador de perfiles y seguridad
├── sync_snapmaker_updates.py                  # Auditor semanal de novedades
├── 3deditos_watcher.py                        # Motor de inteligencia continua, upstream y tendencias
├── CONTRIBUTING.md                            # Guía de contribución para la comunidad
├── README.md                                  # Este manual técnico
├── docs/
│   ├── DFAM_ENGINEERING_RULES.md              # Manual técnico DfAM y reglas de taller validadas
│   ├── WATCHER_RADAR.md                       # Radar vivo de tendencias técnicas y software
│   └── watcher_state.json                     # Estado persistente del watcher diario
└── profiles/process/                          # 8 presets maestros versionados de 3DEDITOS
```
