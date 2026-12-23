# job-fit-screener

**English (short):** A Claude Code skill that screens and ranks job offers
against your personal profile. It applies your hard deal-breakers first, then
scores the survivors — citing one thing your profile provably covers and one
requirement it does *not* prove for each finalist. It never invents matches,
experience, or missing data. It only filters and ranks: it never applies to
anything or contacts anyone.

---

Una skill de Claude Code que filtra y rankea ofertas de trabajo contra tu
perfil personal. Primero aplica tus filtros duros (deal-breakers) y después
puntúa las que pasan, citando la evidencia real en ambos sentidos.

## Qué hace

1. **Carga tu perfil** (`perfil.md`): rol buscado, habilidades con evidencia,
   años, idiomas, modalidad y ciudades aceptadas, piso salarial, deal-breakers
   y preferencias. Lo llenas una sola vez.
2. **Recibe ofertas** como texto pegado, un archivo `.md`/`.txt` con varias
   ofertas, o URLs que la skill lee por ti.
3. **Aplica filtros duros**: cualquier deal-breaker presente en la oferta la
   descarta, con el motivo citado. Un dato ausente (p. ej. salario oculto)
   nunca descarta por sí solo: se marca como «no verificable».
4. **Puntúa el encaje (0–100)** de las que pasan: habilidades, experiencia,
   modalidad/ubicación, salario e idioma. Solo suma lo que tu perfil
   **demuestra**.
5. **Por cada finalista** cita:
   - una responsabilidad de la oferta que tu perfil sí cubre, con su evidencia;
   - un requisito que tu perfil **no** demuestra (el hueco);
   - banderas rojas como observaciones (salario oculto, «salario competitivo»
     sin cifra, requisitos imposibles, tres puestos en uno…).
6. **Entrega** una tabla resumen con el ranking, el detalle por oferta y la
   lista de descartadas con su motivo.

## Reglas de honestidad

- La skill **nunca inventa** coincidencias, experiencia ni habilidades que tu
  perfil no demuestre. Lo no verificable queda en blanco y se dice.
- Si la oferta no declara un dato, se reporta como «no declarado», no se adivina.
- Las banderas rojas son observaciones para que revises, no hechos.
- La skill **solo filtra y rankea**: no postula a ofertas, no contacta
  reclutadores y no envía nada en tu nombre.

## Instalación

1. Copia esta carpeta como `job-fit-screener` dentro de tu carpeta de skills
   de Claude Code:
   - Global: `~/.claude/skills/job-fit-screener/` (en Windows:
     `C:\Users\<tu-usuario>\.claude\skills\job-fit-screener\`)
   - O por proyecto: `<tu-proyecto>/.claude/skills/job-fit-screener/`
2. Abre una sesión nueva de Claude Code: la skill queda disponible por su
   nombre, `job-fit-screener`.

## Uso

1. Crea tu perfil a partir de la plantilla:
   copia `perfil.ejemplo.md`, llénalo con tus datos reales y guárdalo como
   `perfil.md` en tu carpeta de trabajo (o junto a la skill).
   **Tu perfil real es privado: no lo subas a ningún repo público.**
2. Pásale ofertas a Claude, por ejemplo:

   > «Filtra las ofertas de `ofertas.md` contra mi perfil.»

   > «Te pego 12 ofertas, rankéalas y dime cuáles valen mi tiempo.»

3. Recibes el ranking con evidencia, los huecos y las descartadas con motivo.

## Archivos

| Archivo | Qué es |
|---|---|
| `SKILL.md` | Las instrucciones completas de la skill (flujo, puntaje, formato de salida). |
| `perfil.ejemplo.md` | Plantilla de perfil con datos ficticios de ejemplo. |
| `README.md` | Este documento. |

## Limitaciones

- La calidad del ranking depende de tu perfil: habilidades sin evidencia no
  puntúan, así que un perfil pobre produce rankings pobres.
- Si una URL está tras un muro de login o caída, la skill la reporta como
  «no se pudo leer» en vez de inventar su contenido.
- El salario se compara solo cuando la oferta lo declara con cifra y moneda.
- Es una ayuda para decidir dónde vale la pena postular; la decisión final
  (y la postulación) siempre es tuya.

---

Hecho por **cxnfu**.
