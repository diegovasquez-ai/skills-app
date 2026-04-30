---
name: prp
description: "Planificar una feature compleja antes de implementarla. Genera un PRP (Product Requirements Proposal) con objetivo, comportamiento, modelo de datos, y fases. Activar SIEMPRE antes de bucle-agentico, o cuando el usuario dice: planea esto, necesito un sistema de X, quiero agregar algo grande."
context: fork
allowed-tools: Read, Write, Edit, Grep, Glob
---

# Skill: Generar PRP (Product Requirements Proposal)

> Generar un PRP para: $ARGUMENTS

---

## Que es un PRP

Un PRP (Product Requirements Proposal) es el **blueprint de una pieza de tu software**. Define QUE construir antes de escribir una sola linea de codigo.

Es el contrato humano-IA. El humano define el objetivo y el por que. La IA investiga contexto, propone la arquitectura, y genera el plan de fases. Juntos validan antes de ejecutar.

**Sin PRP**: vibe coding al aire, codigo espagueti, features que no encajan.
**Con PRP**: arquitectura clara, fases definidas, aprendizajes que persisten.

---

## Proceso

### Paso 1: Leer el template

Lee el template base de PRP:

```
.claude/PRPs/prp-base.md
```

Este archivo contiene la estructura completa, las secciones obligatorias, y ejemplos de cada campo. Usalo como referencia para generar el PRP.

### Paso 2: Entrevistar al usuario

Si `$ARGUMENTS` no tiene suficiente detalle, haz preguntas cortas y directas para clarificar:

1. **Objetivo**: Que quieres construir? (estado final en 1-2 oraciones)
2. **Por que**: Que problema resuelve? Cual es el valor de negocio?
3. **Criterios de exito**: Como sabes que esta terminado? (3-5 checkboxes medibles)
4. **Restricciones**: Hay algo que NO deba hacer o alguna dependencia critica?

NO hagas las 4 preguntas si el usuario ya dio suficiente contexto. Usa el juicio. Si el objetivo es claro, pregunta solo lo que falta.

### Paso 3: Investigar contexto

Antes de escribir el PRP, investiga el codebase:

- **Grep/Glob**: Buscar codigo existente relacionado con la feature
- **Read**: Leer archivos relevantes para entender patrones actuales
- **Supabase**: Si involucra BD, verificar tablas y estructura existente

Esto alimenta las secciones de Contexto, Referencias, y Arquitectura del PRP.

### Paso 4: Generar el PRP

Crea el archivo PRP siguiendo el template de `prp-base.md`:

**Nombre del archivo**: `.claude/PRPs/prp-{feature-name}.md`

Donde `{feature-name}` es el nombre de la feature en kebab-case.

**Contenido obligatorio**:
- Objetivo (1-2 oraciones)
- Por Que (tabla problema/solucion + valor de negocio)
- Criterios de Exito (checkboxes medibles)
- Comportamiento Esperado (happy path)
- Contexto (referencias, arquitectura propuesta, modelo de datos)
- Hipotesis a Validar (ver seccion abajo)
- Blueprint (SOLO fases, sin subtareas — MAXIMO 4 FASES)
- Secciones vacias de Aprendizajes, Gotchas, y Anti-Patrones

### Paso 4b: Hipotesis a Validar (Lean Startup — Eric Ries)

Toda feature es una apuesta. Antes de construir, define QUE asumes y COMO validarlo:

```markdown
## Hipotesis a Validar
- [ ] H1: [Los usuarios haran X cuando vean Y] → Metrica: [Z]
- [ ] H2: [El feature reducira/aumentara N en M%] → Metrica: [dato medible]
- [ ] H3: [El usuario completara el flujo sin ayuda] → Metrica: [completion rate]
```

**Regla:** Minimo 2 hipotesis, maximo 5. Cada una con metrica binaria (paso/no paso).
Si al terminar la implementacion las hipotesis NO se validan, el feature necesita iteracion, no mas codigo.

### Paso 4c: The Focusing Question (Gary Keller — The ONE Thing)

Antes de generar el Blueprint, responde:

> "Cual es la UNA cosa que al construirla, todo lo demas se vuelve mas facil o innecesario?"

Esta respuesta define la Fase 1 del Blueprint. Todo lo demas es secundario.

### Paso 4d: Constraint de Fases (Esencialismo — Greg McKeown)

> "Less but better."

**REGLA: Maximo 4 fases por PRP.**
- Si el PRP tiene mas de 4 fases, ELIMINA o COMBINA hasta que queden 4
- Si no puedes reducir a 4, el scope es demasiado grande → dividir en 2 PRPs
- Cada fase debe ser deployable independientemente (valor incremental)

### Paso 5: Presentar al usuario

Muestra un resumen del PRP generado:
- Objetivo
- The ONE Thing (que fase es la mas critica)
- Numero de fases (max 4)
- Hipotesis clave a validar
- Decisiones de arquitectura clave
- Pregunta si quiere ajustar algo antes de aprobar

**NO implementes nada todavia.** El PRP debe ser aprobado antes de ejecutar.

---

## Despues del PRP

Una vez aprobado, la implementacion se hace con el skill `/bucle-agentico`, que usa el PRP como guia para ejecutar fase por fase con mapeo de contexto just-in-time.

Los aprendizajes descubiertos durante la implementacion se documentan de vuelta en el PRP (seccion Aprendizajes) para que el conocimiento persista.

---

## Reglas

- SIEMPRE leer `prp-base.md` antes de generar
- NUNCA generar subtareas dentro de las fases (eso lo hace Blueprint)
- NUNCA implementar codigo en este skill (solo generar el documento)
- SIEMPRE investigar el codebase antes de proponer arquitectura
- El PRP se crea en estado `PENDIENTE` hasta que el usuario apruebe
