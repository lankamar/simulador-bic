# 💉 SiBIC - Simulador de Bombas de Infusión Continua

**App educativa móvil SiBIC para simulación de bombas de infusión en enfermería argentina.**

> Reduciendo errores críticos en UCI mediante simulación digital.

---

## 🎯 Objetivo

Herramienta de bolsillo que permite a enfermeros/as:
1. **Identificar** el modelo de bomba (hoy, eligiéndolo de una lista; la identificación por foto con IA está planificada)
2. **Simular** la interfaz operativa para practicar sin riesgo
3. **Resolver** fallas con un buscador de alarmas (los videos están planificados)

## Estado real (diciembre de 2026)

| Pieza | Estado |
|---|---|
| Base de datos `pumps_db.json` | 7 bombas IV y 101 alarmas, con validador |
| Fichas técnicas `data/bombas_especificaciones.json` | 10 bombas (7 IV, Plum 360 y 2 enterales); se usan para el PDF de referencia |
| Dashboard de administración (Streamlit) | Funciona: búsqueda de alarmas, estadísticas, exportación y gestión de usuarios |
| App Flutter | Estructurada, pero **nunca se compiló ni se probó** en un dispositivo: falló la instalación del SDK de Flutter |
| Botoneras simuladas | Sigma Spectrum, Infusomat Space y MI-20; las otras 4 bombas usan una botonera genérica |
| Identificación por foto (IA) | No implementada: la pantalla «escanear» simula la espera y siempre devuelve la misma bomba |
| Videos | No cargados (`data/content_manifest.json` está vacío) |
| Cálculos de dosis o goteo | No existen: la app solo ajusta el flujo y el volumen a mano |

**Importante:** es una herramienta de práctica. No reemplaza el manual del fabricante ni los protocolos del servicio.

## 📱 Bombas Soportadas (MVP)

| Marca | Modelo | Prevalencia |
|-------|--------|-------------|
| Baxter | Sigma Spectrum | Alta (Privado/UCI) |
| B. Braun | Infusomat Space | Alta (Público/Privado) |
| Innovo | MI-20 | Media (Hospitales Provinciales) |

## 🛠️ Stack Tecnológico

- **Frontend:** Flutter (Dart)
- **Backend:** scripts de Python (validación de datos y generación de PDF)
- **Dashboard:** Streamlit
- **Data:** JSON local (Offline-First)

## 📂 Estructura

```
├── lib/              # Flutter App
├── backend/          # Python scripts & dashboard
├── data/             # JSON databases
└── docs/             # PRD, Arquitectura, Pitch Deck
```

## 🚀 Quick Start

```bash
# Validar datos
cd backend/data_validation
python validate_pumps_db.py

# Dashboard admin
cd backend
streamlit run admin_dashboard.py

# App Flutter (requiere Flutter SDK)
flutter run
```

## 🚪 Acceso Público

- 💻 Desktop: https://simulador-bic-lankamar-mhua3wowwbhztwwbbcdwyq.streamlit.app
- 📱 Mobile (optimizado): https://simulador-bic-lankamar-mhua3wowwbhztwwbbcdwyq.streamlit.app?mobile=true

Recomendación: para usuarios en celular compartí el link con `?mobile=true`.

## 📣 Distribución pública

- La app detecta el dispositivo móvil y recarga automáticamente con la interfaz táctil; no se requiere que el usuario agregue parámetros.
- Para guiar la distribución y uso de tokens revisá `docs/DISTRIBUCION_PUBLICA.md`.

## 📘 Guía de bombas impresa

- Consulta el PDF `docs/SiBIC_BOMBAS_REFERENCIA.pdf` para tener una versión imprimible de las 7 bombas con procedimientos y tabla comparativa.
- Para regenerar el PDF usa `scripts/generate_pdf_bombas.py` (requiere `reportlab`).

- ## 📊 Códigos de Alarma Documentados

### Nuevas Bombas Agregadas (Dic 2025)

- **ICU Medical Plum 360** (IV Volumétrica): 5+ códigos de alarma
  - E301, E302, N58, DISTAL_OCCLUSION, PROXIMAL_AIR
  - [Ver: `data/alarms_plum360_complete.json`](data/alarms_plum360_complete.json)

- **Cardinal Health Kangaroo OMNI** (Enteral): 5+ códigos
  - FEED_ERROR, FLOW_ERROR, OCCLUSION, DOOR_OPEN, LOW_BATT
  - [Ver: `data/alarms_kangaroo_flocare.json`](data/alarms_kangaroo_flocare.json)

- **Nutricia Flocare Infinity+** (Enteral Portátil): 5+ códigos  
  - NO_SET, OCC_IN, OCC_OUT, AIR, BATT
  - [Ver: `data/alarms_kangaroo_flocare.json`](data/alarms_kangaroo_flocare.json)

### Documentación Técnica

- Guía de integración: [`docs/ALARM_CODES_INTEGRATION.md`](docs/ALARM_CODES_INTEGRATION.md)
- En la app: **101 alarmas de 7 bombas IV**. Las alarmas de Plum 360 y de las bombas enterales están en `data/`, todavía sin integrar a la app.



## 📄 Licencia

Propietario: **Marcelo Lancry (Lankamar)** - Todos los derechos reservados.

---

*Desarrollado en Argentina 🇦🇷 para enfermería argentina.*

---

*Investigación de Marcelo, basada en evidencia y a la espera de la revisión de sus pares.*
