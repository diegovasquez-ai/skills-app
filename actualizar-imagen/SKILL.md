---
name: actualizar-imagen
description: |
  Investigacion automatizada de mercado para mejorar la calidad de imagenes de PropAds AI.
  Busca nuevas referencias de ads inmobiliarios, extrae patrones ganadores, y actualiza
  el repositorio de inteligencia creativa. Los hallazgos se guardan en recursos/ad-intelligence/
  para que el equipo los implemente.
triggers:
  - actualizar imagen
  - actualizar imagenes
  - update images
  - investigar ads
  - research ads
  - mejorar imagenes
  - nuevas referencias
  - market research
---

# Skill: Actualizar Imagen - Investigacion de Mercado Automatizada

## Objetivo
Ejecutar una investigacion de mercado automatizada que:
1. Busque nuevas referencias de anuncios inmobiliarios de alto rendimiento
2. Extraiga patrones de diseno, copy y conversion
3. Actualice el repositorio de inteligencia creativa de PropAds
4. Genere recomendaciones accionables para mejorar la generacion de imagenes

## Contexto del Sistema

PropAds AI genera anuncios inmobiliarios usando:
- **Motor de imagen**: Gemini 3.1 Flash Image
- **11 Angulos de venta**: inversion, primer_hogar, ubicacion, amenidades, oportunidad, lifestyle, urgencia, tecnico, seguridad_familia, social_proof, educativo
- **7 Tipos de diseno**: A (overlay), B (split), C (infografia), D (carrusel), E (UGC), F (luxury), G (urgencia/disponibilidad)
- **6 Audiencias**: joven_profesional, familia_creciendo, inversionista, jubilado, pareja_joven, empresario
- **Mercado**: LATAM (Mexico, Colombia, Argentina)
- **Repositorio actual**: `recursos/ad-intelligence/` con 50 refs, 95 patrones, 120 hooks, 44 prompts, 28 specs

## Proceso de Investigacion

### Fase 1: Busqueda de Nuevas Referencias (WebSearch + WebFetch)

Buscar en estas fuentes (rotar cada ejecucion):

**Fuentes de Ads Activos:**
- Meta Ad Library: buscar "departamento", "casa en venta", "inversion inmobiliaria"
- Foreplay.co: nuevos swipe files de real estate
- AdCreative.ai blog: tendencias creative performance

**Fuentes de Analisis:**
- Propphy.com blog (nuevos articulos)
- Social media marketing blogs (HubSpot, Buffer, Hootsuite)
- Real estate marketing blogs LATAM (tupuedesvendermas.com, agenciamdi.com)

**Fuentes de Diseno:**
- Dribbble tags: real-estate-ads, luxury-real-estate
- Behance: real estate social media
- Pinterest: real estate ad design

**Fuentes de Benchmarks:**
- WordStream Facebook Ads benchmarks (datos actualizados)
- Madgicx blog (real estate Facebook ads)

Para cada fuente, usar WebFetch con este prompt:
```
Extract ALL real estate ad examples and marketing insights. For each ad: describe visual design (layout, colors, fonts, photo style), copy (hook, headline, CTA), target audience, and why it works. Include any performance data (CTR, CPC, CPL, conversion rates). Be extremely detailed.
```

### Fase 2: Analisis y Clasificacion

Para cada nuevo hallazgo, clasificar segun el sistema PropAds:

**Nueva referencia (REF-XXX):**
```json
{
  "id": "REF-XXX",
  "fuente_url": "...",
  "nombre_anuncio": "...",
  "clasificacion_propads": {
    "angulo_principal": "uno de los 11",
    "tipo_diseno": "A-G",
    "audiencia_target": "una de las 6",
    "formato_recomendado": "1:1|4:5|9:16|16:9"
  },
  "analisis_visual": { "layout": "...", "paleta_colores": ["#hex"], "estilo_fotografia": "..." },
  "analisis_copy": { "hook": "...", "headline": "...", "cta": "..." },
  "por_que_funciona": { "trigger_psicologico": "...", "score_conversion": 7 },
  "adaptacion_propads": { "prompt_imagen_sugerido": "English prompt for Gemini", "ajustes_latam": "..." }
}
```

**Nuevo patron (PAT-XXX):**
```json
{
  "id": "PAT-XXX",
  "categoria": "color|tipografia|layout|copy|formato|psicologia|benchmark|estrategia",
  "insight": "...",
  "fuentes_que_lo_confirman": ["url1"],
  "dato_cuantitativo": "...",
  "aplicacion_propads": "Como implementar en el codigo",
  "prioridad": "alta|media|baja"
}
```

### Fase 3: Actualizacion del Repositorio

1. **Leer archivos existentes:**
   - `recursos/ad-intelligence/repositorio_ads_referencias.json`
   - `recursos/ad-intelligence/patrones_ganadores.json`
   - `recursos/ad-intelligence/hooks_banco.json`

2. **Agregar nuevas entradas** al final de cada array (mantener IDs secuenciales)

3. **Eliminar duplicados:** Si un nuevo hallazgo es similar a uno existente, actualizar el existente en vez de duplicar

4. **Actualizar scores:** Si nuevos datos contradicen scores existentes, ajustar

### Fase 4: Generar Reporte de Mejoras

Crear/actualizar `recursos/ad-intelligence/REPORTE_ACTUALIZACION.md` con:

```markdown
# Reporte de Actualizacion - [FECHA]

## Resumen
- X nuevas referencias agregadas
- Y nuevos patrones descubiertos
- Z hooks nuevos generados

## Hallazgos Clave
[Top 3-5 hallazgos mas impactantes]

## Recomendaciones para Codigo
[Cambios sugeridos a imagePrompts.ts, designVariations.ts, etc.]

## Tendencias Detectadas
[Que esta cambiando en el mercado de ads inmobiliarios]

## Proximos Pasos
[Que investigar en la proxima actualizacion]
```

### Fase 5: Comparar con Sistema Actual

Leer los archivos clave del sistema de generacion:
- `src/lib/ai/prompts/imagePrompts.ts` - ANGLE_PROFILES, UNIVERSAL_IMAGE_RULES
- `src/lib/ai/prompts/designVariations.ts` - 12 variaciones
- `src/lib/ai/prompts/copyPrompts.ts` - ANGLE_FRAMEWORKS

Identificar GAPS entre lo que el sistema hace actualmente y lo que la investigacion recomienda. Documentar cada gap como una tarea accionable.

## Scoring de Nuevos Hallazgos

| Score | Criterio |
|-------|----------|
| 9-10 | Patron con datos de rendimiento documentados (CTR, CPL medido) |
| 7-8 | Patron consistente en 3+ fuentes reputadas |
| 5-6 | Buena practica sin datos cuantitativos |
| 3-4 | Opinion de una sola fuente |
| 1-2 | Practica cuestionable |

## Reglas de Calidad

- Solo agregar referencias con score >= 5
- Cada patron debe tener al menos 1 fuente verificable
- Hooks deben ser 7-12 palabras en espanol LATAM
- Prompts de imagen deben ser ejecutables por Gemini (ingles tecnico)
- Eliminar contenido duplicado o contradictorio
- Priorizar hallazgos especificos de LATAM sobre genericos

## Output Esperado

Despues de ejecutar este skill, el usuario tendra:
1. Repositorio actualizado con nuevas referencias y patrones
2. Reporte de cambios en REPORTE_ACTUALIZACION.md
3. Recomendaciones especificas para mejorar imagePrompts.ts y archivos relacionados
4. Nuevos hooks para el banco de hooks

## Frecuencia Recomendada

- **Semanal**: Busqueda rapida (3-5 fuentes, 15 min)
- **Mensual**: Investigacion completa (todas las fuentes, 1 hora)
- **Trimestral**: Auditoria profunda + re-scoring basado en datos reales
