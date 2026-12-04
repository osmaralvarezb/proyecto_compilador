# Guía para la revisión en vivo (grupo 8)

## Antes de la revisión
1. `pip install sv-ttk` (sólo la primera vez).
2. Desde la carpeta del proyecto: `python main.py`.
3. Probar un programa de esta carpeta de principio a fin (ver abajo) en la misma computadora que se llevará.

## Para cada programa (los 7 pasos del PDF)
1. **Cargar el programa**: Archivo → Abrir → `ejemplos/grupo8/ejN_....txt` (o pegarlo en el editor y Guardar como).
2. **Procesarlo**: botones Léxico, Sintáctico, Semántico.
3. **Árbol válido**: pestañas "Árbol Sintáctico" y "Árbol Anotado"; la pestaña Errores debe decir "(sin errores semánticos)".
4. **Generar el .tm**: botón **Intermedio**. Se escriben `ejN_....tm` y `ejN_....ci` junto al fuente (ver pestaña Log).
5. **Mostrar el código**: pestaña "Código Intermedio" (instrucciones TM con dirección, opcode y operandos) y,
   como extra, "Código intermedio de tres direcciones" (.ci).
6. **Ejecutar en la TM**: botón **Ejecutar**. Cada `cin` abre un cuadro "Entrada (IN)"; la salida aparece en la pestaña "Ejecución".
7. **Comprobar el resultado** con la tabla de abajo.

Opcional, para enseñar el simulador por consola igual que `tm.exe` (después de generar el .tm):
`python tm.py ejemplos/grupo8/ej1_cambio.tm` y luego `g` (ejecutar), `r` (registros), `d 0 10` (memoria), `i 0 20` (instrucciones), `q`.

## Datos de prueba y resultados esperados
| Programa | Entradas | Salida esperada |
|---|---|---|
| ej1_cambio | 135.50, 200 | Cambio a entregar: 64.5 |
| ej2_expresion_pq | 3, 4 | P^3 + Q^4 - 2*P^2 = 265 / Satisfacen la expresion = 1 |
| ej2_expresion_pq | 1, 6 | ... = 1295 / No satisfacen la expresion = 0 |
| ej3_descuento | 400 · 1000 · 5000 · 15000 · 20000 | pagar 400.0 · 950.0 · 4450.0 · 12300.0 · 15000.0 |
| ej4_ceros | 5, 0, 3, 0, 0, -1 | Cantidad de ceros: 3 |
| ej5_vinos | N=3; 10 20 30 40 50; 5 25 0 5 5; 1 15 2 3 4 | totales por año 150, 40, 25; año 2 sin tipo 3; totales por tipo 16, 60, 32, 48, 59; año con más tipo 2: 2 (25 litros) |

## Qué explicar si lo preguntan
- **Correspondencia árbol → TM**: está al inicio de `cgen.py` (nodo "if" ↔ IfK, "do-until" ↔ RepeatK, "=" ↔ AssignK, etc.).
- **Saltos**: `emitSkip` reserva la instrucción del salto, `emitBackup` regresa a ella cuando ya se conoce el destino,
  `emitRM_Abs` calcula el desplazamiento relativo a pc (`destino - (emitLoc + 1)`) y `emitRestore` vuelve al final.
- **Variables**: la dirección de cada variable sale de la tabla de símbolos (columna Dirección) y se usa como `d(5)` (gp).
- **Temporales**: se guardan en `tmpOffset(6)` (mp), bajando desde la dirección 1023.
- **Cambios a la TM** (autorizados por la docente para soportar float y cadenas): DIVF, INF, OUTC, OUT sin texto extra,
  memoria de instrucciones de 8192. `%` y `^` no necesitan instrucciones nuevas: se arman con DIV/MUL/SUB y un ciclo.
- **Limitación del lenguaje**: no hay menos unario; `-1` se escribe `0 - 1` en el fuente (al ejecutar sí se teclea `-1`).
