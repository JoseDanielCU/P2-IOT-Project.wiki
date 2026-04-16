# Caso de Negocio - Sprint 2
## 4. Finanzas

### 4.1 Metodologia y supuestos

Este presupuesto se construyo con base en:

- Alcance funcional implementado y en curso en el repositorio (MVP web con autenticacion, perfil, dashboard energetico, importacion/exportacion de datos, CI/CD y seguridad).
- Backlog del proyecto (20 HU visibles en board, con 6 cerradas y 14 abiertas al corte).
- Contexto academico: equipo de estudiantes de Ingenieria de Sistemas (7mo semestre, EAFIT), con costos optimizados y uso intensivo de herramientas free/education.
- Referencias de mercado para infraestructura cloud y base de datos (Render, DigitalOcean, Supabase).
- Tasa de cambio usada para conversion: **1 USD = 3,580.17 COP** (consulta del 15-abr-2026).

Horizonte de pre-operacion considerado: ciclo de construccion hasta MVP V2 y preparacion de piloto inicial.

---

### 4.2 Presupuesto Pre-Operacion

#### 4.2.1 Resumen global (tabla solicitada)

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|---|---:|---:|---:|---:|
| PERSONAL | paquete pre-operacion | 18,180,000 | 1 | 18,180,000 |
| EQUIPOS | paquete pre-operacion | 2,850,000 | 1 | 2,850,000 |
| LICENCIAS ACTIVOS DIGITALES | paquete pre-operacion | 417,000 | 1 | 417,000 |
| TRANSPORTE | paquete pre-operacion | 360,000 | 1 | 360,000 |
| REGISTRO DE PROPIEDAD INTELECTUAL | paquete pre-operacion | 300,000 | 1 | 300,000 |
| PUBLICIDAD | paquete pre-operacion | 400,000 | 1 | 400,000 |
| **TOTAL** |  |  |  | **22,507,000** |

> Recomendacion profesional: agregar una reserva de imprevistos del 10% (2,250,700 COP), para un total recomendado de **24,757,700 COP**.

#### 4.2.2 Detalle por rubro

**Personal (18,180,000 COP)**

| Perfil | Tarifa de referencia (COP/h) | Horas estimadas | Subtotal (COP) |
|---|---:|---:|---:|
| Scrum Master / Dev | 22,000 | 180 | 3,960,000 |
| Backend Developer | 22,000 | 180 | 3,960,000 |
| Frontend Developer | 22,000 | 180 | 3,960,000 |
| Data Engineer | 22,000 | 150 | 3,300,000 |
| QA / Tester | 20,000 | 150 | 3,000,000 |
| **Total** |  | **840** | **18,180,000** |

**Equipos (2,850,000 COP)**

| Concepto | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|
| Depreciacion de portatiles del equipo | 350,000 | 5 | 1,750,000 |
| Kits IoT / medidores para pruebas (o equivalentes de laboratorio) | 450,000 | 2 | 900,000 |
| Almacenamiento/backup fisico de apoyo | 200,000 | 1 | 200,000 |
| **Total** |  |  | **2,850,000** |

**Licencias y activos digitales (417,000 COP)**

| Concepto | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|
| Dominio anual (.com) | 57,000 | 1 | 57,000 |
| Hosting y BD para pruebas pre-operativas | 120,000 | 2 meses | 240,000 |
| Herramientas colaborativas/diseno (plan contingencia no estudiantil) | 120,000 | 1 | 120,000 |
| **Total** |  |  | **417,000** |

**Transporte (360,000 COP)**

| Concepto | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|
| Reuniones presenciales de trabajo | 4,000 | 60 trayectos | 240,000 |
| Visitas de levantamiento/validacion | 6,000 | 20 trayectos | 120,000 |
| **Total** |  |  | **360,000** |

**Registro de propiedad intelectual (300,000 COP)**

| Concepto | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|
| Registro de software (DNDA) | 0 | 1 | 0 |
| Soporte juridico/documental para proceso de registro | 300,000 | 1 | 300,000 |
| **Total** |  |  | **300,000** |

**Publicidad (400,000 COP)**

| Concepto | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|
| Pauta digital de reclutamiento para piloto | 250,000 | 1 | 250,000 |
| Material de difusion y demo academica | 150,000 | 1 | 150,000 |
| **Total** |  |  | **400,000** |

#### 4.2.3 Grafica de distribucion del presupuesto

```mermaid
pie showData
    title Distribucion del presupuesto pre-operacion (COP)
    "Personal" : 18180000
    "Equipos" : 2850000
    "Licencias activos digitales" : 417000
    "Transporte" : 360000
    "Propiedad intelectual" : 300000
    "Publicidad" : 400000
```

---

### 4.3 Presupuesto de la Operacion

#### 4.3.1 Costos fijos mensuales

| Rubro | Valor mensual (COP) |
|---|---:|
| Infraestructura cloud (app + BD + backups base) | 180,000 |
| Dominio, DNS y certificados | 8,000 |
| Observabilidad y seguridad operativa | 40,000 |
| Mantenimiento tecnico (20 h/mes) | 440,000 |
| Soporte funcional (8 h/mes) | 160,000 |
| Coordinacion operativa (4 h/mes) | 100,000 |
| **TOTAL COSTOS FIJOS MENSUALES** | **928,000** |

#### 4.3.2 Costos variables

| Rubro | Valor por unidad o cliente |
|---|---:|
| Ingesta y almacenamiento incremental de datos | 1,200 COP por hogar activo / mes |
| Egreso y consumo API incremental | 900 COP por hogar activo / mes |
| Notificaciones y alertas | 700 COP por hogar activo / mes |
| Soporte variable / onboarding incremental | 1,200 COP por hogar activo / mes |
| Costo transaccional (cuando se habilite trading real) | 450 COP por transaccion |

**Costo variable de referencia por hogar activo:** **4,000 COP/mes**

#### 4.3.3 Modelo de costo operativo mensual

Formula recomendada:

\[
\text{Costo Operativo Mensual} = 928{,}000 + (4{,}000 \times H) + (450 \times T)
\]

Donde:

- \(H\) = hogares activos por mes.
- \(T\) = transacciones de energia por mes (si aplica).

Escenarios de ejemplo:

| Escenario | H (hogares) | T (transacciones) | Costo mensual estimado (COP) |
|---|---:|---:|---:|
| Piloto pequeno | 50 | 100 | 1,173,000 |
| Piloto medio | 100 | 300 | 1,463,000 |
| Piloto ampliado | 200 | 700 | 2,043,000 |

```mermaid
pie showData
    title Composicion de costos fijos mensuales (COP)
    "Mantenimiento tecnico" : 440000
    "Soporte funcional" : 160000
    "Coordinacion" : 100000
    "Cloud base" : 180000
    "Observabilidad y seguridad" : 40000
    "Dominio y DNS" : 8000
```

---

### 4.4 Comparacion de alternativas de infraestructura (referencia)

> Esta comparacion es solo para la capa de infraestructura tecnica base (sin talento humano).

| Alternativa | Composicion | USD/mes aprox. | COP/mes aprox. |
|---|---|---:|---:|
| A. Minima estudiantil | Render Starter ($7) + Render Postgres Basic-256MB ($6) | 13 | 46,542 |
| B. Piloto recomendado | Render Standard ($25) + Render Postgres Basic-1GB ($19) | 44 | 157,527 |
| C. Escalable inicial | DigitalOcean 2vCPU/4GB ($24) + Supabase Pro ($25) | 49 | 175,428 |

**Recomendacion para Sprint 2 y validacion temprana:** Alternativa **B**, por equilibrio entre estabilidad, simplicidad operativa y costo.

---

### 4.5 Notas de decision para el Caso de Negocio

- La mayor carga economica de pre-operacion es **personal** (aprox. 80.8%), coherente con un producto de software desarrollado por equipo humano especializado.
- El costo de infraestructura es bajo frente al talento humano, lo que favorece iteracion rapida en contexto universitario.
- El backlog todavia tiene alta carga de desarrollo (HU abiertas en IA y Comunidad), por lo que se recomienda mantener la reserva de imprevistos y revisar este presupuesto al cierre de Sprint 3.
- Este presupuesto esta calibrado para un **MVP academico profesionalizable**, no para despliegue nacional masivo.

---

### 4.6 Fuentes de referencia usadas

- Repositorio del proyecto (codigo + workflows + seguridad + docker).
- Wiki del proyecto (Sprint 0/1, arquitectura, calidad, backlog).
- Board de backlog en GitHub Projects (Proyecto #9).
- Precios de referencia de infraestructura:
  - Render pricing
  - DigitalOcean Droplets pricing
  - Supabase pricing
- Tipo de cambio USD/COP consultado via API publica (15-abr-2026).
