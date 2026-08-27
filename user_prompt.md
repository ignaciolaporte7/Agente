# User Prompts

## Promos_1.xlsx

# TAREA
 
Analizá el listado de promociones @[Promos_1.xlsx]   y clasificá cada promoción de acuerdo con la fecha de vencimiento.
 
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
 
# EJEMPLO ESPERADO
 
{
"fecha_analisis": "2026-08-31",
"resumen": {
"total_promociones": 120,
"activas": 70,
"proximas_a_vencerse": 25,
36
"errores": 2
},
"detalle": [
{
"promocion": "Descuento Supermercados",
"fecha_vencimiento": "2026-09-15",
"dias_restantes": 15,
"estado": "PROXIMA_A_VENCERSE"
}

---

## Promos_2.xlsx

# TAREA
 
Analizá el listado de promociones @[Promos_2.xlsx]    y clasificá cada promoción de acuerdo con la fecha de vencimiento.
 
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
 
# EJEMPLO ESPERADO
 
{
"fecha_analisis": "2026-08-31",
"resumen": {
"total_promociones": 120,
"activas": 70,
"proximas_a_vencerse": 25,
36
"errores": 2
},
"detalle": [
{
"promocion": "Descuento Supermercados",
"fecha_vencimiento": "2026-09-15",
"dias_restantes": 15,
"estado": "PROXIMA_A_VENCERSE"
}

---

## Promos_3.xlsx

# TAREA
 
Analizá el listado de promociones @[Promos_3.xlsx] y clasificá cada promoción de acuerdo con la fecha de vencimiento.
 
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
 
# EJEMPLO ESPERADO
 
{
"fecha_analisis": "2026-08-31",
"resumen": {
"total_promociones": 120,
"activas": 70,
"proximas_a_vencerse": 25,
36
"errores": 2
},
"detalle": [
{
"promocion": "Descuento Supermercados",
"fecha_vencimiento": "2026-09-15",
"dias_restantes": 15,
"estado": "PROXIMA_A_VENCERSE"
}
