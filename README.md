# Pibolge19 v2.0 — Malbolge Unshackled (3^19) en Pitón

[![Version](https://img.shields.io/badge/version-2.0-blue.svg)](https://github.com/DannyBaanks/Pibolge19)
[![Pitón](https://img.shields.io/badge/lenguaje-Pitón-yellow.svg)](https://github.com/DannyBaanks/PITON)
[![Paridad](https://img.shields.io/badge/paridad%20bolge19-5%2F5%20PASS-brightgreen.svg)]()

Malbolge **Unshackled** (modelo de memoria 3¹⁹ = 1 162 261 467 celdas) escrito
en [Pitón](https://github.com/DannyBaanks/PITON), el lenguaje de Danny que
traduce Python a español.

Miembro Unshackled de la **Flota de Consenso Multi-Oráculo v2.0** junto a `Zigbolge19 v2.0`, `Cobolge19 v2.0` y `Fortranbolge19 v2.0`.

## Semántica (port bit-exacto de `bolge19/main.zig`)

- `mcrz`: crazy de 9 dígitos base-9 (`CRZ2`, 144 entradas) + 1 dígito ternario
  (`CRAZY_TBL`); la cadena de rotación es base-9, no base-3.
- `mrot`: rotación por tercios (`THIRD = 3¹⁸`), no la `rot` clásica.
- Decode con `offs[3]` derivados de `THIRD` según fast20, idéntico a bolge19.
- Cadena perezosa por zonas: contigua `[S, zone_start)` + patrón de período 6
  más allá; overlay de escrituras en `AutoHashMap`.
- EOF en `op 23` → `a ← END-1` (no es halt como en Malbolge Classic).
- Encrypt con tabla XLAT de 141 caracteres (`"[hj9>," + tabla94`); se aplica
  siempre si el valor bruto de la celda es `(0,140]` — sin el `-33` de Classic.

## Ejecutar

```powershell
piton ejecutar pibolge19.piton <imagen.mb> [max_pasos]
# o directo:
py -m piton.cli ejecutar pibolge19.piton <imagen.mb> [max_pasos]
```

## Verificación diferencial vs `bolge19.exe` (Zig)

Cinco programas Malbolge reales sobre 3¹⁹, todos **byte-idénticos** (stdout) y
con mismo estado final:

| Programa | pasos | out |
|---|---|---|
| reproducer.mal (MalboGost) | 1947 | reproduce el fuente Python del quine |
| hello.malbolge | 39 | ASCII 33 |
| program.mal (M3) | 6 | `AZ` id |
| echo.mal | 2 | `A` |
| program.mal (M0) | 3 | `A` |

Bug encontrado durante desarrollo del port: el XLAT real empieza con
`"[hj9>,"` (prefijo de 6 chars); omitirlo mantiene la "longitud 135 = definida"
pero rompe la traducción exacta en un paso lejano — divergencia silenciosa.
El detector lo localizó comparando el write log de `_gostdiff` con el exe de
bolge19 (occupies value 74 vs 81 en celda 98, paso 0).

## Limitaciones

- No incluye `--normalize` ni los CSVs de anclaje de bolge19; es solo el
  bucle de ejecución central.
- La narrativa "3^19 = Malbolge Unshackled" está tomada del repositorio
  `malbolge-lisp-forensics`, no verificada aquí contra el `fast20.c` original
  upstream; solo contra el binario `bolge19.exe`.
