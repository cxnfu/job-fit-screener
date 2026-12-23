---
name: job-fit-screener
description: Screen and rank job offers against a personal profile — filtra y rankea ofertas de trabajo contra un perfil personal. Use when the user wants to evaluate job listings, filter job offers, rank jobs by fit, decide which offers are worth applying to, or asks "qué ofertas me convienen", "filtra estas ofertas", "rank these jobs", "screen these job offers". Applies hard deal-breaker filters first, then scores and ranks the survivors with cited evidence. Never invents matches or experience.
---

# Job Fit Screener

Filtra y rankea ofertas de trabajo contra el perfil de una persona. Primero aplica
filtros duros (deal-breakers), después puntúa y ordena las que pasan, y por cada
oferta finalista cita la evidencia real: qué cubre el perfil y qué NO demuestra.

Esta skill SOLO filtra y rankea. Nunca postula a una oferta, nunca contacta a un
reclutador y nunca envía nada en nombre del usuario.

## Regla de oro: nada se inventa

- Solo puedes afirmar un encaje si la oferta lo pide Y el perfil lo demuestra con
  evidencia escrita en el perfil. Si el perfil no lo menciona, no existe.
- Lo que no se pueda verificar queda **en blanco** y se dice explícitamente
  («el perfil no demuestra esto»). Jamás completes huecos con suposiciones.
- Si la oferta no declara un dato (salario, modalidad, idioma), dilo: «no declarado».
  No lo adivines ni lo trates como cumplido ni como incumplido.
- Las banderas rojas son **observaciones** («ojo con esto»), nunca hechos ni
  acusaciones contra la empresa.

## Paso 1 — Cargar el perfil

Busca el perfil del usuario en este orden:

1. `perfil.md` en la carpeta de trabajo actual.
2. `perfil.md` junto a esta skill (la carpeta donde vive este SKILL.md).

Si no existe en ninguno de los dos lugares, detente y dile al usuario que cree su
perfil a partir de `perfil.ejemplo.md` (misma carpeta que esta skill), llenando:

- Rol(es) que busca
- Habilidades **con evidencia** (proyecto, trabajo o logro que las respalde)
- Años de experiencia
- Idiomas y nivel
- Modalidad aceptada (remoto / híbrido / presencial) y ciudades aceptadas
- Piso salarial (y moneda)
- Deal-breakers duros (condiciones que descartan una oferta sí o sí)
- Preferencias (suman puntos, no descartan)

Sin perfil no hay filtrado: un perfil vacío o genérico produce rankings basura.
Si el perfil existe pero le falta un campo clave (piso salarial o deal-breakers),
avísalo antes de seguir y trabaja con lo que haya, marcando lo que quedó sin filtro.

## Paso 2 — Obtener las ofertas

El usuario puede entregar las ofertas de cualquiera de estas formas:

- **Texto pegado** en la conversación (una o varias ofertas).
- **Un archivo** `.md` o `.txt` con varias ofertas (separadas por títulos,
  líneas de `---` o numeración). Lee el archivo completo.
- **URLs** de ofertas: lee cada URL y extrae el texto de la oferta. Si una URL no
  se puede leer (muro de login, página caída), repórtala como «no se pudo leer»
  y sigue con las demás; no inventes su contenido.

Si no hay ofertas en el mensaje, pregúntale al usuario dónde están.

## Paso 3 — Normalizar cada oferta

De cada oferta extrae, solo con lo que el texto dice:

| Campo | Nota |
|---|---|
| Título del puesto | |
| Empresa | «no declarada» si no aparece |
| Modalidad y ubicación | remoto / híbrido / presencial + ciudad |
| Salario declarado | cifra y moneda, o «no declarado» |
| Requisitos | lista literal de lo que pide |
| Responsabilidades | lista literal de lo que haría |

## Paso 4 — Filtros duros (deal-breakers)

Compara cada oferta contra los deal-breakers del perfil. Ejemplos típicos:
presencial en una ciudad no aceptada, salario declarado por debajo del piso,
idioma que el perfil no tiene, requisito legal que el perfil no cumple, modalidad
que el perfil rechaza.

- **Un solo deal-breaker presente = oferta descartada.** Sin excepciones y sin
  «pero casi»: el usuario los definió como duros.
- Por cada descartada, cita el motivo con evidencia: el deal-breaker del perfil y
  el fragmento de la oferta que lo viola.
- Si un deal-breaker **no se puede evaluar** porque la oferta no declara el dato
  (p. ej. salario oculto y el piso es deal-breaker), la oferta NO se descarta:
  pasa al puntaje con la bandera «no verificable: [dato]» y el hueco anotado.
  Nunca descartes por un dato ausente.

## Paso 5 — Puntaje de encaje (solo las que pasaron el filtro)

Puntúa de 0 a 100 con estos criterios. Solo suma puntos lo que el perfil
**demuestra**; un requisito sin evidencia en el perfil suma 0 en su rubro.

| Criterio | Puntos | Cómo se asigna |
|---|---|---|
| Habilidades | 0–40 | Proporción de habilidades pedidas que el perfil demuestra con evidencia. |
| Experiencia | 0–20 | Años y nivel pedidos vs. los del perfil. Si pide más años de los demostrados, puntaje parcial o cero según la brecha. |
| Modalidad y ubicación | 0–15 | Coincidencia total = 15. Híbrido cuando el perfil prefiere remoto (sin ser deal-breaker) = parcial. |
| Salario | 0–15 | Declarado y ≥ piso = según qué tan por encima esté. **No declarado = 5** y bandera. Declarado pero sin moneda clara = trátalo como no declarado. |
| Idioma | 0–10 | La oferta pide un idioma y el perfil lo tiene al nivel pedido o mayor. |

Veredictos orientativos: **80–100** encaje fuerte · **60–79** encaje bueno con
huecos · **40–59** encaje flojo · **<40** apenas encaja. El veredicto final lo
justifica el detalle, no solo el número.

## Paso 6 — Detalle por oferta finalista

Por cada oferta que pasó el filtro, incluye:

1. **Evidencia a favor**: cita UNA responsabilidad de la oferta que el perfil sí
   cubre, junto con la evidencia del perfil que la respalda (proyecto/logro).
2. **Hueco**: cita UN requisito de la oferta que el perfil **no demuestra**
   (si hay varios, el más importante). Si el perfil cubre todo lo pedido, dilo
   tal cual: «sin huecos detectados contra el perfil».
3. **Banderas rojas** (observaciones, no hechos). Revisa si la oferta:
   - Oculta el salario o dice «salario competitivo» / «a convenir» sin cifra.
   - Pide requisitos imposibles o contradictorios (p. ej. más años de experiencia
     en una tecnología que los años que la tecnología lleva existiendo).
   - Junta dos o tres puestos en uno («full-stack + DevOps + soporte 24/7»).
   - Promete compensación variable sin cifras («bonos ilimitados»).
   - No declara empresa, modalidad o ubicación.
   Solo reporta las que de verdad aparezcan en el texto; si no hay ninguna, omite
   la sección.

## Paso 7 — Entrega

Presenta el resultado en este orden exacto:

1. **Tabla resumen** de las que pasaron: `# | Oferta (título — empresa) | Score | Veredicto`.
2. **Detalle por oferta** (paso 6), en el orden del ranking.
3. **Descartadas**: una línea por oferta con su motivo citado (paso 4).
4. **No se pudieron leer**: URLs o archivos que fallaron, si los hubo.

Cierra con una línea de conteo: «Pasaron X de Y ofertas». No recomiendes postular
como una orden; el ranking es información para que el usuario decida.

## Ejemplo de pedido

> «Filtra las ofertas de `ofertas.md` contra mi perfil.»

> «Te pego 12 ofertas de LinkedIn, rankéalas y dime cuáles valen mi tiempo.»
