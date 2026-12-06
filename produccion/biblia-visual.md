# Biblia visual

> Referencia fija para generar imágenes y video con IA. **Todo prompt se arma copiando bloques de aquí**, sin reescribirlos: así los personajes y lugares se ven iguales en los 22 episodios.
>
> Los bloques están **en inglés** porque los generadores de imagen y video siguen mejor los prompts en ese idioma. Las explicaciones van en español.

---

## 1. Estilo de la serie (✅ decidido: cinemática de videojuego)

3D semirrealista, como las escenas cinemáticas de un videojuego de aventura actual. No es fotorrealismo ni dibujo animado: personajes con piel, pelo y ropa detallados, luz dramática y color muy trabajado.

**Por qué:** encaja con las ventanas del sistema (estética de videojuego), no parece contenido infantil, y los generadores mantienen mejor la coherencia de un personaje estilizado que la de una cara fotorrealista.

### Bloque de estilo (va al final de TODOS los prompts)
```
Cinematic video game cutscene style, semi-realistic 3D characters with detailed skin, hair and clothing, painterly textures, dramatic volumetric lighting, shallow depth of field, rich cinematic color grading, primitive tribal world with no modern objects. No text, no letters, no watermark on screen.
```

### Formato (va siempre al final, escrito en palabras)
```
Vertical portrait format, nine by sixteen.
```

---

## 2. Paleta por zona

Añadir al prompt la línea de color de la zona. Es lo que hace reconocible cada episodio de un vistazo.

| Zona | Ep. | Bloque de color |
|---|---|---|
| Kaywa (noche) | 1, 4 | `Deep starry night blue palette, cool moonlight, warm orange ember accents.` |
| Kaywa (día) | 1–5, 18 | `Warm green and ochre palette, golden morning sunlight, soft haze of hearth smoke.` |
| Primer bosque | 6 | `Light fresh green palette, dappled sunlight through leaves.` |
| Pradera de los Vientos | 7, 18 | `Golden grass and green palette, wide open sky, wind-swept light.` |
| Bosque Oscuro | 8 | `Desaturated grey-blue palette, almost colorless, thin grey light from above.` |
| El río | 9 | `Blue and muddy brown palette, mist and spray catching the light.` |
| La playa | 10 | `Golden sand and deep sea blue palette, late afternoon sun, glints on metal armor.` |
| Maraqa | 11 | `Turquoise water and sand palette by day; warm bonfire orange at night.` |
| Cuevas de los Ancestros | 12–13 | `Black and amber torchlight palette` → `black with pale blue glow from a luminous stone.` |
| Hakaru | 14–15 | `Cold white snow and grey stone palette, visible breath vapor.` |
| Bosque de los Susurros | 16–17 | `Moss green and white fog palette, soft diffused light.` |
| Bosque de Espinas | 18–19 | `Dark green and blood-red thorn palette, beige canvas tents, campfire orange.` |
| Desierto de Seret | 20 | `Red and orange desert palette, harsh white sun; deep blue night sky.` |
| Templo y nave | 21–22 | `Grey stone turning into glowing neon blue, deep black shadows.` |

**El azul de la Espiral** (marca, Agua del Ojo, piedra de luz, nave) es siempre el mismo: `pale glowing cyan-blue light`. Es el hilo visual de la serie: no usar ese tono para nada más.

---

## 3. Personajes

### Cómo usar estos bloques
1. **Primero se genera la hoja de referencia** de cada personaje (sección 3.1) con un generador de imagen (Muse Image u otro) y se guarda la mejor.
2. En cada plano se pega el **bloque del personaje** tal cual, más los **añadidos del episodio** (evolución visual).
3. Si el generador admite imagen de referencia, se sube siempre la hoja guardada.

### 3.1 Prompt de hoja de referencia (character sheet)
Plantilla; se sustituye `[BLOQUE]` por el del personaje:
```
Character reference sheet of [BLOQUE]. Four views on a neutral light grey background: front view, three-quarter view, side profile, and full body standing pose. Same character, same outfit, consistent proportions, even studio lighting. Cinematic video game cutscene style, semi-realistic 3D character, detailed skin, hair and clothing. No text, no letters, no watermark.
```

### Nahu — protagonista
```
NAHU: a lean, wiry 16-year-old tribal hunter boy with sun-tanned brown skin, long straight black hair reaching his shoulders, half tied back with a thin leather strip, large dark attentive eyes, expressive face, slim athletic build. On the inner side of his left wrist, a thin spiral-shaped birthmark slightly lighter than his skin.
```
**Ropa inicial (Ep. 1–5):**
```
Wearing a rabbit-fur loincloth and a rabbit-fur belt sash, simple leather sandals, and a small leather satchel strapped across his chest.
```
**Añadidos por episodio** (se acumulan; pegar todos los que correspondan):

| Desde | Añadido |
|---|---|
| Ep. 1 | `An obsidian knife with a bone handle tucked in his belt.` |
| Ep. 3 | `A small leather canteen hanging at his side.` |
| Ep. 6 | `A single wolf fang on a leather cord around his neck. Three thin healed scars on his right forearm.` |
| Ep. 7 | `The obsidian knife has a small chip missing from its edge.` |
| Ep. 9–10 | `Barefoot, soaking wet, hair dripping.` (sin sandalias) |
| Ep. 11 | `Woven palm-fiber sandals.` (sustituye a las de cuero) |
| Ep. 15 | `An oversized hardened leather jacket that reaches his knees, sleeves rolled up. A tall wooden spear with white ribbons strapped to his back.` |
| Ep. 17 | `A smooth silver-grey machete with an engraved spiral tucked in his belt.` |
| Ep. 19 | `A ragged arrow hole in the back of the leather jacket, near the left shoulder.` |

**Lo que nunca cambia:** pelo medio recogido, la marca en la muñeca **izquierda**, la bolsa cruzada al pecho. Si un clip pone la marca en la derecha, se descarta.

### Toran — padre
```
TORAN: a tall, muscular tribal man around 42 years old, sun-tanned brown skin, long black braided hair with grey at the temples, thick eyebrows, hard serious gaze, old hunting scars on his arms and chest. A wolf-pelt mantle over his shoulders and a curved bone horn hanging from a cord on his chest.
```

### Sela — madre
```
SELA: a tribal woman around 38 years old, kind face, large warm dark eyes, sun-tanned brown skin, long black hair with grey streaks decorated with small bone beads. A light-colored hide tunic, a seed necklace, and a small herb pouch at her waist. Her fingertips are faintly stained green from working with plants.
```

### Viejo Ib — anciano narrador
```
OLD IB: a very thin, hunched elderly tribal man around 80, deep wrinkles, long white braided beard, milky clouded eyes, faded tattoos on his arms. A mantle of feathers and furs, leaning on a wooden staff carved with spirals.
```

### Ilka — lectora de marcas (Ep. 13–14)
```
ILKA: a 17-year-old coastal girl with light brown skin, freckles across her nose from the sea sun, wavy dark brown hair with tiny seashells braided into it, sharp curious eyes. Palm-fiber and thin leather clothing, seashell bracelets, a small wooden tablet and a stick of charcoal in a pouch.
```
Ep. 13: `Scratches on her arms, a wound on her leg, wrists tied at first.`

### Borak "La Roca" — campeón de Hakaru (Ep. 14–16)
```
BORAK: a huge man around 30, nearly two meters tall, enormously broad shoulders, shaved head, short black beard, a nose broken several times, white war paint lines shaped like mountains across his bare chest, goat-skin trousers, stone bracelets, barefoot. A loud, cheerful, proud presence.
```

### Jefa de Maraqa (Ep. 11)
```
MARAQA CHIEF: a firm, respected woman around 45, light brown sea-weathered skin, several seashell necklaces, a headdress of white seabird feathers, calm stern eyes.
```

### Colonos (Ep. 10, 19, 22)
```
COLONISTS: pale-skinned foreign soldiers in steel breastplates and crested helmets, thick woolen clothing, tall boots, carrying long matchlock muskets, swords and longbows. Their banners show an invented emblem, never a real country's flag.
```
**Capitán Varek (Ep. 19, 22):** `A tall man in a dark cloak, no helmet, always seen strictly from behind, his face never visible.`

### Nómadas de Seret (Ep. 20)
```
DESERT NOMADS: people with deeply sun-cured skin wrapped in layered red and ochre cloth, light-colored eyes. Their pack animals are long-necked, thin-legged creatures native to this world (not camels).
```
Viejo nómada: `An old nomad man with a creased face and pale eyes.` · Niña: `A curious nomad girl about ten years old.`

### Bandidos (Ep. 13)
```
BANDITS: three filthy cave raiders in ragged furs: MURR, the leader, with a scar across his mouth; GOR, huge and slow; SIK, skinny and nervous.
```

### Cazadores (Ep. 22, escena final)
```
HUNTERS: tall armored figures in sleek hunting helmets and dark plated armor, always in silhouette, faces never visible, lit only by dim red light inside their ship.
```

---

## 4. Lugares (bloques de escenario)

```
KAYWA: a small primitive village of round mud-and-straw huts in a lush green valley, cooking smoke rising, a central fire circle, a small spring pool nearby that glows faintly cyan-blue at night.
```
```
RABBIT HOLLOW: a grassy hollow near the village, tall grass, the ground riddled with rabbit burrows, a mountain peak on the horizon.
```
```
TABOO BOUNDARY: a line of stacked stones and animal skulls on top of a green hill above the village.
```
```
DARK FOREST: gigantic ancient trees blocking out the sky, total silence, roots like walls, almost no light.
```
```
THE RIVER: a wide, furious brown river with foam and drifting uprooted trees.
```
```
THE BEACH: an open beach with rocks and fishing nets; three enormous wooden sailing ships anchored offshore, rowboats and canvas tents on the sand.
```
```
MARAQA: a coastal fishing village of huts on wooden stilts, canoes, nets hung to dry, seashells everywhere, at a river mouth.
```
```
ANCESTOR CAVES: dark stone tunnels with ancient trap slabs, wall cracks hiding stone spears, old cave paintings in red ochre.
```
```
HAKARU: a stone village on a windswept snowy mountain top, goats, smoke, and a ring of standing stones in the center used for ritual fights.
```
```
WHISPERING FOREST: a mossy maze-like forest in thick white fog, trees with hollow knots, standing stones with holes that sing in the wind.
```
```
THORN FOREST: a dense forest behind a wall of giant thorny brambles with red thorns as long as fingers.
```
```
SERET DESERT: endless red dunes and rock canyons under a white-hot sun.
```
```
TEMPLE CANYON: a narrow red canyon with a perfectly smooth, impossibly flat stone slab door set into the rock wall, with three concentric carved stone rings and a spiral-shaped hollow at the center.
```
```
THE SHIP: a colossal smooth silver-grey spaceship resting inside a gigantic cavern, covered in dust and hanging roots, with a huge spiral painted on its hull, waking up with lines of glowing cyan-blue light.
```

---

## 5. Objetos clave

| Objeto | Bloque |
|---|---|
| Cuchillo de obsidiana | `A glossy black obsidian knife with a bone handle wrapped in leather, a small spiral engraved at the base of the blade.` |
| Cantimplora del Agua del Ojo | `A cured leather canteen with a wooden stopper; the water inside glows faintly cyan-blue when it moves.` |
| Metal desconocido | `A hand-sized fragment of smooth grey metal with one perfectly curved edge, no rust at all, clearly manufactured.` |
| Piedra de luz | `A fist-sized translucent stone glowing with pale cyan-blue light.` |
| Lanza de Borak | `A tall hardwood spear with a polished stone tip bound with sinew and white ribbons.` |
| Hoja de Piedra-Cielo | `A smooth silver-grey machete that looks like flowing water, never rusted, with a spiral engraved on the blade.` |

---

## 6. Ventanas del sistema (se hacen en edición, no con IA)

Plantillas en CapCut o After Effects, siempre iguales. Medidas para video de 1080 × 1920.

| Elemento | Especificación |
|---|---|
| **Color** | Cian `#38E8FF`, fondo del panel al 25–30% de opacidad, borde al 80% |
| **Borde** | Línea fina con una pequeña **espiral** en la esquina superior izquierda |
| **Fuente** | Sans serif técnica y muy legible (por ejemplo, *Rajdhani* o *Exo 2*, gratuitas en Google Fonts), 54–64 px, mayúsculas para títulos |
| **Zona** | Tercio superior: entre y = 220 y y = 700 px, con margen izquierdo de 60 px y sin pasar de x = 880 (a la derecha están los botones de la app) |
| **Entrada y salida** | Aparece con un destello y un desplazamiento de 10 px hacia abajo (0,2 s); sale con un fundido (0,2 s) |
| **Duración** | 2–3 s (excepciones: Ep. 2 y Ep. 22, 4–5 s) |
| **Fallos (Ep. 2–12)** | Letras con caracteres combinados (`T̷Í̶T̵U̸L̷O̶`), separación de color rojo/cian de 2–4 px y temblor leve. Desde el Ep. 13, limpias |
| **Alerta (Ep. 19)** | Mismo diseño en rojo `#FF3B3B` con el símbolo ⚠ |
| **Indicadores** | Vida y `AGUA DEL OJO x/5`: una línea de texto sin marco, 40 px, esquina superior izquierda, mismo cian |
| **Subtítulos de los colonos** | Parte baja, entre y = 1150 y y = 1350 (por encima del texto de la app), blancos con borde negro; con fallos al estilo de las ventanas hasta el Ep. 19 |
| **Sonidos** | "Ding" suave para ventanas normales; uno más largo y grave para títulos y logros. Guardar los dos archivos y usar siempre los mismos |
| **Contador** | `Ep. X/22` al final de cada episodio, centrado, blanco, con el mismo fundido |
