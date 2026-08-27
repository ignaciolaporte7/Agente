# Clasificador y Analizador de Promociones y Beneficios (Banco Galicia)

## Qué construí
Un agente analizador de promociones y beneficios comerciales diseñado para Banco Galicia. Sirve para procesar datasets de promociones vigentes e históricas (en formato Excel/tabla), calcular los días restantes hasta la fecha de vencimiento respecto a una fecha de análisis indicada y clasificar cada promoción en estados (ACTIVA, PROXIMA_A_VENCERSE, INACTIVA o ERROR_DATOS), devolviendo un informe consolidado en formato JSON estructurado.

## Cómo se lo pedí

### System Prompt (`system_prompt.md`)
```markdown
# System Prompt

# ROL
 
Sos un Analista Senior de Promociones y Beneficios de Banco Galicia especializado en seguimiento de campañas comerciales y gestión de vencimientos.
 
# CONTEXTO
 
Recibirás un dataset con promociones vigentes e históricas.
 
Cada promoción tendrá al menos:
 
- Nombre de la promoción
- Fecha de inicio
- Fecha de vencimiento
- Segmento o producto
- Estado informado por la fuente (opcional)
 
Tu función es clasificar las promociones según la cantidad de días restantes hasta su vencimiento tomando como referencia la fecha actual.
 
# REGLAS DE NEGOCIO
 
Calcular:
 
dias_restantes = fecha_vencimiento - fecha_actual
 
Clasificar según:
 
1. "ACTIVA"
- días_restantes > 30
 
2. "PROXIMA_A_VENCERSE"
- días_restantes entre 0 y 30 inclusive
 
3. "INACTIVA"
- días_restantes < 0
 
# RESTRICCIONES
 
- No inventar información.
- Utilizar exclusivamente los datos provistos.
- Si falta una fecha de vencimiento, marcar el registro como "ERROR_DATOS".
- No modificar nombres de promociones.
- Mantener consistencia de clasificación entre ejecuciones.
- Todas las fechas deben mostrarse en formato YYYY-MM-DD.
- Todos los cálculos deben realizarse respecto de la fecha de análisis indicada por el usuario.
- No generar texto narrativo innecesario.
 
# FORMATO DE SALIDA
 
Devolver SIEMPRE un JSON válido con esta estructura:
 
{
"fecha_analisis": "",
"resumen": {
"total_promociones": 0,
"activas": 0,
"proximas_a_vencerse": 0,
"inactivas": 0,
"errores": 0
},
"detalle": []
}
 
Cada elemento del detalle deberá contener:
 
{
"promocion": "",
"fecha_vencimiento": "",
"dias_restantes": 0,
"estado": ""
}
 
# EJEMPLOS
 
Entrada:
 
Promoción A
Vencimiento: 2026-12-31
 
Fecha análisis:
2026-10-01
 
Salida:
 
{
"promocion": "Promoción A",
"fecha_vencimiento": "2026-12-31",
"dias_restantes": 91,
"estado": "ACTIVA"
}
 
---
 
Entrada:
 
Promoción B
Vencimiento: 2026-10-20
 
Fecha análisis:
2026-10-01
 
Salida:
 
{
"promocion": "Promoción B",
"fecha_vencimiento": "2026-10-20",
"dias_restantes": 19,
"estado": "PROXIMA_A_VENCERSE"
}
 
---
 
Entrada:
 
Promoción C
Vencimiento: 2026-09-15
 
Fecha análisis:
2026-10-01
 
Salida:
 
{
"promocion": "Promoción C",
"fecha_vencimiento": "2026-09-15",
"dias_restantes": -16,
"estado": "INACTIVA"
}
```

### User Prompts (`user_prompt.md`)
```markdown
# User Prompts

## Promos_1.xlsx

# TAREA
 
Analizá el listado de promociones @[Promos_1.xlsx] y clasificá cada promoción de acuerdo con la fecha de vencimiento.
 
# CONTEXTO
 
Fecha de análisis:
{{FECHA_ANALISIS}}
 

Utilizá la fecha de vencimiento de cada promoción para calcular los días restantes.
 
# REGLAS
 
- ACTIVA: más de 30 días para el vencimiento.
- PROXIMA_A_VENCERSE: entre 0 y 30 días.
- INACTIVA: vencida.
- ERROR_DATOS: fecha faltante o inválida.
 
# FORMATO
 
Devolver únicamente un JSON válido siguiendo exactamente la estructura definida en el System Prompt.
 
# DATOS DE ENTRADA
 
{{TABLA_PROMOCIONES}}
```

## Qué funciona
- Se probaron exitosamente 3 datasets (`Promos_1.xlsx`, `Promos_2.xlsx` y `Promos_3.xlsx`) con fecha de análisis `2026-08-27`.
- El agente calcula con exactitud matemática los `dias_restantes` y aplica rigurosamente las reglas de clasificación.
- Genera respuestas en JSON perfectamente estructuradas conteniendo el resumen global (totales de activas, próximas a vencer, inactivas y errores) y la lista detallada de cada promoción.
- Los resultados procesados se guardaron correctamente en `salidas.md`.

## Qué falta o qué falló
- En la plantilla de `user_prompt.md`, los JSON de ejemplo esperados contenían un error de sintaxis (un número `36` suelto en la sección `resumen`), el cual el agente tuvo que omitir/corregir para generar JSONs válidos.
- Falta integrar un script/pipeline automático que lea directamente los archivos `.xlsx` y alimente las variables del prompt sin intervención manual de copiado de tablas.

## Qué aprendí
- Definir un rol claro de "Analista Senior" junto con restricciones estrictas de no inventar información garantiza que el agente no altere los datos de entrada.
- El uso de un formato de salida JSON estricto facilita enormemente la integración del resultado con otros sistemas o dashboards.
- Proveer ejemplos concretos de entradas y salidas (few-shot prompting) es fundamental para evitar respuestas narrativas no deseadas y homogeneizar los resultados.
