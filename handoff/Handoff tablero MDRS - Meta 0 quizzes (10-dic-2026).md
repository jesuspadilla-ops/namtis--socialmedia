# Handoff · Tablero MDRS: Meta trae visitas pero 0 quizzes (10-dic-2026)

**Para:** el chat de RRSS de NAMTIS (app de escritorio, con acceso al servidor y a Chrome).
**Viene de:** el informe diario de Meta Ads del 10-dic-2026 (corre en la nube, sin acceso a namtis.io, al servidor ni a Chrome).
**Contexto:** el tablero namtis.io/tablero-mdrs y el aviso del quiz los armamos Jesús y Claude el 9-dic-2026. Sergio/Scanda NO participa en esto. El respaldo del parche del 9-dic está en `/home/ubuntu/backup-meta-2026-12-09/`.

## El problema
Foto del tablero generada a las 18:07 UTC (12:07 pm CDMX) del 10-dic:

| Origen | Visitas | Terminaron | Clics |
|---|---|---|---|
| meta | 261 | **0** | 17 |
| (directo) | 19 | 1 | 1 |
| linkedin | 13 | 5 | 3 |
| sitio | 7 | 4 | 4 |
| instagram | 6 | 0 | 0 |
| prueba | 1 | 1 | 0 |

- Funnel total: 307 visitas → 15 iniciaron → 11 terminaron → 25 clics a registro → 8 llegaron → 1 registro (estimado).
- En "Por campaña · anuncio · placement", **todas** las filas de `mdrs_prueba_dic26` (los 9 anuncios × todos los placements) tienen Iniciaron 0 y Terminaron 0.
- "Por nivel de score": la fila **null** tiene 17 clics a registro y 0 terminaron (gente que va al registro sin hacer el quiz, probablemente desde Meta).
- Pie del tablero: "Logins con UTM del quiz sin visita registrada (no contados): 1".
- El tráfico que no viene de Meta sí convierte: 46 visitas → 15 iniciaron → 11 terminaron.

## Lo que ya se descartó
- **El quiz funciona dentro del navegador de Facebook.** El 10-dic, después de las 12:07, Jesús abrió un anuncio desde la app de Facebook y llegó hasta el registro. Falta confirmar si contestó las 10 preguntas o se fue directo a "registrarse".
- **Los anuncios están bien.** Los 9 están ACTIVOS, ligados a la página Namtis y a @namtis.io, y el UTM está correcto: `utm_source=meta&utm_medium=paid&utm_campaign=mdrs_prueba_dic26&utm_content=<anuncio>` + `utm_term={{placement}}`.
- **No hay atribución escondida en otro origen:** los 11 "terminaron" suman exacto entre directo, linkedin, sitio y prueba.

## Hipótesis principal
El quiz guarda el id de la visita en el almacenamiento del navegador (localStorage, sessionStorage o cookie). Dentro de la app de Facebook ese almacenamiento falla, se reinicia o no se comparte. Así los eventos "inició" y "terminó" se registran sin el id de la visita y no se ligan a la fila de Meta (en el tablero, Llegaron/Registros se atribuyen por el id de la visita al quiz). El "login con UTM sin visita registrada" encaja con esto.

Hipótesis secundaria (a descartar): la gente de Meta de verdad no empieza el quiz, porque la página empuja el botón de registro antes que el test. Eso explicaría los 17 clics con score null. Pero 0 de 261 es demasiado parejo para ser solo comportamiento.

## Plan
1. **Regenerar el tablero** (hoy es una foto, no se actualiza en vivo) y ver si la prueba de Jesús aparece, con qué origen y si quedó como "inició/terminó" o solo como "clic".
   - Si aparece en meta con Terminaron 1 → la medición sirve y el problema es de página/mensaje.
   - Si no aparece, o cae en "directo" → es medición. Seguir con el paso 2.
2. **Revisar en el código del quiz (/score) cómo se crea y se guarda el id de la visita**, y si cada evento (inició, respuesta, terminó, clic a registro) lo manda junto con el UTM. Envolver en try/catch cualquier acceso a localStorage/sessionStorage.
3. **Arreglar:** que el id de la visita y el UTM viajen con cada evento (en memoria y/o en la URL), sin depender solo del almacenamiento del navegador. Opcional: guardar el UTM también en cada evento, para atribuir por UTM aunque falle el id.
4. **Probar desde la app de Facebook e Instagram** (abrir un anuncio, hacer el quiz completo) y regenerar el tablero hasta ver Iniciaron/Terminaron en la fila de meta.
5. Hacer respaldo antes de tocar el servidor, como el 9-dic.

## Reglas
- No tocar la campaña de Meta (presupuestos, estados, anuncios): sigue corriendo. Jesús decide el día 7 (16-dic-2026).
- Las visitas de Meta del 9 y 10-dic probablemente no se recuperan. El arreglo sirve de aquí en adelante.
- Metas de la prueba: CTR ≥ 1% · costo por visita ≤ $8 · **costo por test completado ≤ $40 MXN** (hoy no se puede medir por este problema).

## Números de Meta (para cruzar)
Acumulado al 10-dic ~10 am CDMX: $134.53 MXN, 7,618 impresiones, 143 clics en el enlace, **132 visitas a la página** (landing_page_view), $1.02 por visita, CTR 1.88%. El 98% del gasto fue en Facebook (feed 74%); en Instagram, $2.71.
