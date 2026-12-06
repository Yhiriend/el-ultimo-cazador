# El Último Cazador

> **Título de trabajo de la Parte 1:** *El Hijo de la Estrella Caída*

Serie de **shorts verticales (9:16)** generados con IA para TikTok, YouTube Shorts y Reels. Es una aventura primitiva con mecánicas de videojuego (ventanas de estado, estadísticas, habilidades e inventario) que al final de la Parte 1 se revela como **ciencia ficción**.

Un chico de una tribu primitiva rompe el tabú de su aldea para explorar el mundo. Por el camino gana objetos, habilidades y aliados, y descubre que los "dioses" de las leyendas llegaron en una nave espacial… y que su pueblo desciende de ellos.

---

## Estado del proyecto

| Elemento | Estado |
|---|---|
| Historia general de la Parte 1 | ✅ Aprobada |
| Personajes y nombres | ✅ Aprobados |
| Sistema de videojuego | ✅ Aprobado |
| Desglose en 22 episodios | ✅ Aprobado |
| Lore ampliado (línea de tiempo, facciones, fichas) | ✅ Aprobado |
| Diálogos | ✍️ Completos en borrador (Ep. 01–22), pendientes de revisión |
| Producción (prompts y video) | 🛠️ En curso: biblia visual, voces y piloto del Ep. 01 |

---

## Estructura del repositorio

```
el-ultimo-cazador/
├── README.md                      ← estás aquí
├── historia/
│   ├── sinopsis.md                ← idea central, tono, formato y misterios
│   └── linea-de-tiempo.md         ← lore: de la caída de la nave al presente
├── mundo/
│   ├── lugares.md                 ← cada zona del mapa
│   ├── mapa.md                    ← direcciones, ruta y calendario del viaje
│   └── facciones.md               ← tribus, colonos y bandidos
├── personajes/
│   ├── README.md                  ← índice y relaciones
│   ├── nahu.md · toran.md · sela.md · viejo-ib.md
│   ├── ilka.md · borak.md · colonos.md
│   └── secundarios.md
├── sistema/
│   ├── README.md                  ← origen del sistema y sincronización
│   ├── estadisticas.md
│   ├── habilidades.md
│   ├── titulos-y-misiones.md
│   └── progresion-parte-1.md      ← nivel y eventos episodio por episodio
├── objetos/
│   ├── armas.md
│   ├── objetos-clave.md
│   └── inventario.md
├── partes/
│   └── parte-1/
│       ├── README.md              ← la historia completa por actos
│       └── capitulos/             ← un archivo por episodio (ep01 … ep22)
└── produccion/
    ├── guia-produccion-ia.md      ← reglas, herramientas y flujo de trabajo
    ├── biblia-visual.md           ← estilo, bloques de personajes, lugares y ventanas
    ├── voces.md                   ← fichas de voz para ElevenLabs
    ├── prompts/parte-1/           ← prompts plano a plano (ep01 = piloto)
    ├── decisiones.md              ← registro de decisiones tomadas
    └── analisis-mercado.md        ← por qué este formato (tendencias y monetización)
```

## Cómo trabajar en el repo

- **Cada episodio** tiene su archivo en `partes/parte-1/capitulos/` con gancho, desarrollo, cliffhanger, eventos del sistema y un espacio para los diálogos.
- **Si cambia algo del lore** (un nombre, una habilidad, un objeto), se actualiza en su carpeta y se anota en [produccion/decisiones.md](produccion/decisiones.md).
- **Las partes nuevas** van en `partes/parte-2/`, con la misma estructura.
