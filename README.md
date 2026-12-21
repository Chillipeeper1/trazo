# Trazo

> Nombre temporal del proyecto.

**Trazo es una red social hecha para artistas que no quieren que su trabajo se use para entrenar inteligencia artificial.** Es un lugar donde pueden publicar su obra, encontrar a su gente en comunidades y compartir su proceso creativo en videos cortos, con la tranquilidad de que su arte sigue siendo suyo.

---

## La idea

Hoy, muchos artistas dependen de plataformas generalistas donde su trabajo compite con todo tipo de contenido, es difícil encontrar a otros creadores con intereses parecidos y, además, su obra puede terminar usada para entrenar modelos de IA sin su consentimiento.

Trazo propone lo contrario: un espacio pensado desde cero para quienes crean, donde el arte es lo central, la comunidad es parte del producto y el respeto por la obra de cada artista es una regla, no una opción.

## Nuestro compromiso: tu obra no es material de entrenamiento

Este es el principio que da origen al proyecto.

- **Trazo no usará el contenido de sus artistas para entrenar modelos de inteligencia artificial**, ni propios ni de terceros.
- **No venderemos ni licenciaremos ese contenido** para que otros lo usen con ese fin.
- **Los términos de uso prohibirán expresamente** que terceros recopilen o usen el contenido publicado en la plataforma para entrenar IA.
- **Se aplicarán medidas razonables para dificultar la recolección automática** de obras (por ejemplo, señales de exclusión y límites al acceso automatizado) y se irán reforzando con el tiempo.
- **Habrá un canal claro para reportar** usos indebidos de una obra, dentro y fuera de la plataforma.

**Una nota de honestidad:** ninguna medida puede garantizar protección total de lo que se publica en internet. Lo que sí podemos prometer es no participar nunca en ese uso, hacer lo posible por dificultarlo, ser transparentes sobre lo que hacemos y lo que no, y actuar cuando se detecten abusos.

## ¿Para quién es?

- Artistas de cualquier disciplina (ilustración, pintura, fotografía, música, danza, diseño, animación, escritura, artesanía y más) que quieren compartir su trabajo sin que se use para entrenar IA.
- Personas que están empezando y buscan feedback y apoyo.
- Creadores que quieren mostrar su proceso, no solo el resultado final.
- Aficionados y público que disfrutan descubrir y apoyar arte hecho por personas.

## ¿Qué se puede hacer en Trazo?

### Publicar contenido
Cada artista tiene un perfil propio donde puede compartir su obra: imágenes, texto y otros formatos creativos.

### Comunidades y grupos
Espacios temáticos donde los artistas se reúnen alrededor de una técnica, un estilo o un interés (por ejemplo, acuarela, música electrónica o ilustración digital) para conversar, compartir y colaborar.

### Videos cortos
Clips breves, al estilo de las redes de video actuales, para mostrar procesos creativos, avances de una obra, tutoriales rápidos o presentaciones de un trabajo terminado.

### Descubrimiento
Un feed para encontrar artistas y obras nuevas, y seguir a quienes más inspiran.

## Principios

- **El arte primero.** La plataforma debe resaltar el trabajo de los artistas, no ahogarlo en ruido.
- **Tu obra es tuya.** El contenido pertenece a quien lo crea y no se usa para entrenar IA.
- **Comunidad antes que métricas.** Importa más la conversación y el apoyo mutuo que la competencia por números.
- **Transparencia.** Decir con claridad qué se hace con el contenido y qué no, sin letra pequeña.
- **Un espacio seguro.** Reglas de comunidad claras y moderación desde el inicio.
- **Empezar pequeño.** Primero algo sencillo que funcione y que la gente quiera usar; después, crecer.

## Alcance del MVP

La primera versión busca validar la idea con una comunidad pequeña de artistas. Incluye lo esencial:

- [ ] Registro y perfil de artista
- [ ] Publicación de obras
- [ ] Creación de comunidades y grupos
- [ ] Videos cortos
- [ ] Feed básico para descubrir contenido
- [ ] Reportar y moderar contenido
- [ ] Términos de uso que prohíban el uso del contenido para entrenar IA
- [ ] Medidas básicas para dificultar la recolección automática de obras
- [ ] Canal para reportar usos indebidos de una obra

Fuera del alcance por ahora: recomendaciones personalizadas, monetización, mensajería privada y cualquier función que no sea necesaria para validar la idea.

## Tecnologías

Para el prototipo usamos herramientas con plan gratuito, que nos dejan construir rápido y sin costo mientras validamos la idea. Elegimos piezas estándar y fáciles de reemplazar para poder migrar sin reescribir todo si el proyecto crece.

| Capa | Tecnología | Para qué se usa |
|---|---|---|
| Interfaz | [React](https://react.dev/) + [Vite](https://vite.dev/) (JavaScript) | Pantallas y componentes de la app |
| Navegación | React Router | Rutas entre Inicio, Discover, Reels y Perfil |
| Instalable | PWA (app web instalable) | Que se pueda usar desde el celular sin tienda de apps |
| Base de datos | [Supabase](https://supabase.com/) (PostgreSQL) | Usuarios, publicaciones, comunidades, comentarios y reportes |
| Autenticación | Supabase Auth | Registro e inicio de sesión |
| Seguridad de datos | Row Level Security (RLS) de PostgreSQL | Cada persona solo ve y modifica lo que le corresponde |
| Imágenes y videos | [Cloudflare R2](https://developers.cloudflare.com/r2/) | Almacenamiento de archivos (compatible con la API de S3, sin costo por descarga) |
| Hospedaje | [Cloudflare](https://www.cloudflare.com/) (Workers con archivos estáticos) | Publicar la app web |
| Código y tareas | GitHub | Repositorio, issues y pull requests |

### Cómo evitamos quedar atados a un proveedor

- **Base de datos estándar.** Usamos PostgreSQL común, sin depender de funciones exclusivas de un proveedor.
- **Esquema en migraciones.** La estructura de la base de datos vive en archivos versionados dentro del repositorio (`supabase/migrations`), no solo en un panel web.
- **Archivos con API estándar.** El almacenamiento usa la API de S3, que casi cualquier alternativa también soporta.
- **Configuración fuera del código.** Direcciones y llaves se guardan en variables de entorno, nunca en el repositorio.
- **Copias de seguridad propias.** Hacemos respaldos periódicos de la base de datos, porque el plan gratuito no los incluye de forma automática.

### Seguridad y protección de las obras

Estas son las piezas técnicas con las que apoyamos el compromiso de no permitir entrenamiento de IA con la obra de los artistas. Recuerda que ninguna medida es absoluta (ver "Nuestro compromiso").

- Acceso al contenido solo con sesión iniciada, controlado con RLS.
- Bloqueo de rastreadores de IA en el borde de Cloudflare (requiere un dominio propio, pendiente).
- Archivo `robots.txt` y etiquetas `noai` / `noimageai` como señales de exclusión. Son señales voluntarias: respetarlas depende de quien rastrea.
- Límites de acceso automatizado y, más adelante, direcciones de imágenes firmadas con caducidad.

### Plan de crecimiento

Los planes gratuitos tienen límites de almacenamiento, tráfico y uso. Si Trazo tiene buena acogida, el plan es migrar por partes (base de datos, archivos y hospedaje) a infraestructura propia o de pago, aprovechando que usamos estándares abiertos.

## Preguntas abiertas

Cosas que el equipo debe decidir temprano:

- ¿Se permitirá publicar contenido generado con IA? ¿Con una etiqueta obligatoria, en secciones separadas o no se permitirá?
- ¿Cómo se verificará que quien publica una obra es su autor?
- ¿Qué proceso seguirá el equipo ante un reporte de uso indebido?

## Estado del proyecto

**En etapa de ideación y planeación.** Todavía no hay una versión usable.

## Hoja de ruta general

1. **Definir**: acordar la visión, el alcance del MVP, las reglas de la comunidad y la política sobre IA.
2. **Diseñar**: bocetar las pantallas y la experiencia principal.
3. **Construir**: desarrollar el MVP en ciclos cortos, con demos semanales.
4. **Probar**: invitar a un grupo reducido de artistas y recoger sus opiniones.
5. **Aprender y ajustar**: decidir los siguientes pasos según lo que se observe.

## Equipo y colaboración

Trazo se construye entre personas con distintos perfiles y niveles de experiencia. Todas las contribuciones son bienvenidas, no solo las técnicas: diseño, ideas, redacción, pruebas, contacto con artistas y organización de la comunidad.

Si quieres participar, habla con el equipo para ver en qué puedes aportar. Más adelante se agregará una guía de contribución con los pasos para colaborar.

## Licencia

Por definir.# Trazo

> Nombre temporal del proyecto.

**Trazo es una red social hecha para artistas que no quieren que su trabajo se use para entrenar inteligencia artificial.** Es un lugar donde pueden publicar su obra, encontrar a su gente en comunidades y compartir su proceso creativo en videos cortos, con la tranquilidad de que su arte sigue siendo suyo.

---

## La idea

Hoy, muchos artistas dependen de plataformas generalistas donde su trabajo compite con todo tipo de contenido, es difícil encontrar a otros creadores con intereses parecidos y, además, su obra puede terminar usada para entrenar modelos de IA sin su consentimiento.

Trazo propone lo contrario: un espacio pensado desde cero para quienes crean, donde el arte es lo central, la comunidad es parte del producto y el respeto por la obra de cada artista es una regla, no una opción.

## Nuestro compromiso: tu obra no es material de entrenamiento

Este es el principio que da origen al proyecto.

- **Trazo no usará el contenido de sus artistas para entrenar modelos de inteligencia artificial**, ni propios ni de terceros.
- **No venderemos ni licenciaremos ese contenido** para que otros lo usen con ese fin.
- **Los términos de uso prohibirán expresamente** que terceros recopilen o usen el contenido publicado en la plataforma para entrenar IA.
- **Se aplicarán medidas razonables para dificultar la recolección automática** de obras (por ejemplo, señales de exclusión y límites al acceso automatizado) y se irán reforzando con el tiempo.
- **Habrá un canal claro para reportar** usos indebidos de una obra, dentro y fuera de la plataforma.

**Una nota de honestidad:** ninguna medida puede garantizar protección total de lo que se publica en internet. Lo que sí podemos prometer es no participar nunca en ese uso, hacer lo posible por dificultarlo, ser transparentes sobre lo que hacemos y lo que no, y actuar cuando se detecten abusos.

## ¿Para quién es?

- Artistas de cualquier disciplina (ilustración, pintura, fotografía, música, danza, diseño, animación, escritura, artesanía y más) que quieren compartir su trabajo sin que se use para entrenar IA.
- Personas que están empezando y buscan feedback y apoyo.
- Creadores que quieren mostrar su proceso, no solo el resultado final.
- Aficionados y público que disfrutan descubrir y apoyar arte hecho por personas.

## ¿Qué se puede hacer en Trazo?

### Publicar contenido
Cada artista tiene un perfil propio donde puede compartir su obra: imágenes, texto y otros formatos creativos.

### Comunidades y grupos
Espacios temáticos donde los artistas se reúnen alrededor de una técnica, un estilo o un interés (por ejemplo, acuarela, música electrónica o ilustración digital) para conversar, compartir y colaborar.

### Videos cortos
Clips breves, al estilo de las redes de video actuales, para mostrar procesos creativos, avances de una obra, tutoriales rápidos o presentaciones de un trabajo terminado.

### Descubrimiento
Un feed para encontrar artistas y obras nuevas, y seguir a quienes más inspiran.

## Principios

- **El arte primero.** La plataforma debe resaltar el trabajo de los artistas, no ahogarlo en ruido.
- **Tu obra es tuya.** El contenido pertenece a quien lo crea y no se usa para entrenar IA.
- **Comunidad antes que métricas.** Importa más la conversación y el apoyo mutuo que la competencia por números.
- **Transparencia.** Decir con claridad qué se hace con el contenido y qué no, sin letra pequeña.
- **Un espacio seguro.** Reglas de comunidad claras y moderación desde el inicio.
- **Empezar pequeño.** Primero algo sencillo que funcione y que la gente quiera usar; después, crecer.

## Alcance del MVP

La primera versión busca validar la idea con una comunidad pequeña de artistas. Incluye lo esencial:

- [ ] Registro y perfil de artista
- [ ] Publicación de obras
- [ ] Creación de comunidades y grupos
- [ ] Videos cortos
- [ ] Feed básico para descubrir contenido
- [ ] Reportar y moderar contenido
- [ ] Términos de uso que prohíban el uso del contenido para entrenar IA
- [ ] Medidas básicas para dificultar la recolección automática de obras
- [ ] Canal para reportar usos indebidos de una obra

Fuera del alcance por ahora: recomendaciones personalizadas, monetización, mensajería privada y cualquier función que no sea necesaria para validar la idea.

## Tecnologías

Para el prototipo usamos herramientas con plan gratuito, que nos dejan construir rápido y sin costo mientras validamos la idea. Elegimos piezas estándar y fáciles de reemplazar para poder migrar sin reescribir todo si el proyecto crece.

| Capa | Tecnología | Para qué se usa |
|---|---|---|
| Interfaz | [React](https://react.dev/) + [Vite](https://vite.dev/) (JavaScript) | Pantallas y componentes de la app |
| Navegación | React Router | Rutas entre Inicio, Discover, Reels y Perfil |
| Instalable | PWA (app web instalable) | Que se pueda usar desde el celular sin tienda de apps |
| Base de datos | [Supabase](https://supabase.com/) (PostgreSQL) | Usuarios, publicaciones, comunidades, comentarios y reportes |
| Autenticación | Supabase Auth | Registro e inicio de sesión |
| Seguridad de datos | Row Level Security (RLS) de PostgreSQL | Cada persona solo ve y modifica lo que le corresponde |
| Imágenes y videos | [Cloudflare R2](https://developers.cloudflare.com/r2/) | Almacenamiento de archivos (compatible con la API de S3, sin costo por descarga) |
| Hospedaje | [Cloudflare](https://www.cloudflare.com/) (Workers con archivos estáticos) | Publicar la app web |
| Código y tareas | GitHub | Repositorio, issues y pull requests |

### Cómo evitamos quedar atados a un proveedor

- **Base de datos estándar.** Usamos PostgreSQL común, sin depender de funciones exclusivas de un proveedor.
- **Esquema en migraciones.** La estructura de la base de datos vive en archivos versionados dentro del repositorio (`supabase/migrations`), no solo en un panel web.
- **Archivos con API estándar.** El almacenamiento usa la API de S3, que casi cualquier alternativa también soporta.
- **Configuración fuera del código.** Direcciones y llaves se guardan en variables de entorno, nunca en el repositorio.
- **Copias de seguridad propias.** Hacemos respaldos periódicos de la base de datos, porque el plan gratuito no los incluye de forma automática.

### Seguridad y protección de las obras

Estas son las piezas técnicas con las que apoyamos el compromiso de no permitir entrenamiento de IA con la obra de los artistas. Recuerda que ninguna medida es absoluta (ver "Nuestro compromiso").

- Acceso al contenido solo con sesión iniciada, controlado con RLS.
- Bloqueo de rastreadores de IA en el borde de Cloudflare (requiere un dominio propio, pendiente).
- Archivo `robots.txt` y etiquetas `noai` / `noimageai` como señales de exclusión. Son señales voluntarias: respetarlas depende de quien rastrea.
- Límites de acceso automatizado y, más adelante, direcciones de imágenes firmadas con caducidad.

### Plan de crecimiento

Los planes gratuitos tienen límites de almacenamiento, tráfico y uso. Si Trazo tiene buena acogida, el plan es migrar por partes (base de datos, archivos y hospedaje) a infraestructura propia o de pago, aprovechando que usamos estándares abiertos.

## Preguntas abiertas

Cosas que el equipo debe decidir temprano:

- ¿Se permitirá publicar contenido generado con IA? ¿Con una etiqueta obligatoria, en secciones separadas o no se permitirá?
- ¿Cómo se verificará que quien publica una obra es su autor?
- ¿Qué proceso seguirá el equipo ante un reporte de uso indebido?

## Estado del proyecto

**En etapa de ideación y planeación.** Todavía no hay una versión usable.

## Hoja de ruta general

1. **Definir**: acordar la visión, el alcance del MVP, las reglas de la comunidad y la política sobre IA.
2. **Diseñar**: bocetar las pantallas y la experiencia principal.
3. **Construir**: desarrollar el MVP en ciclos cortos, con demos semanales.
4. **Probar**: invitar a un grupo reducido de artistas y recoger sus opiniones.
5. **Aprender y ajustar**: decidir los siguientes pasos según lo que se observe.

## Equipo y colaboración

Trazo se construye entre personas con distintos perfiles y niveles de experiencia. Todas las contribuciones son bienvenidas, no solo las técnicas: diseño, ideas, redacción, pruebas, contacto con artistas y organización de la comunidad.

Si quieres participar, habla con el equipo para ver en qué puedes aportar. Más adelante se agregará una guía de contribución con los pasos para colaborar.

## Licencia

Por definir.# Trazo

> Nombre temporal del proyecto.

**Trazo es una red social hecha para artistas que no quieren que su trabajo se use para entrenar inteligencia artificial.** Es un lugar donde pueden publicar su obra, encontrar a su gente en comunidades y compartir su proceso creativo en videos cortos, con la tranquilidad de que su arte sigue siendo suyo.

---

## La idea

Hoy, muchos artistas dependen de plataformas generalistas donde su trabajo compite con todo tipo de contenido, es difícil encontrar a otros creadores con intereses parecidos y, además, su obra puede terminar usada para entrenar modelos de IA sin su consentimiento.

Trazo propone lo contrario: un espacio pensado desde cero para quienes crean, donde el arte es lo central, la comunidad es parte del producto y el respeto por la obra de cada artista es una regla, no una opción.

## Nuestro compromiso: tu obra no es material de entrenamiento

Este es el principio que da origen al proyecto.

- **Trazo no usará el contenido de sus artistas para entrenar modelos de inteligencia artificial**, ni propios ni de terceros.
- **No venderemos ni licenciaremos ese contenido** para que otros lo usen con ese fin.
- **Los términos de uso prohibirán expresamente** que terceros recopilen o usen el contenido publicado en la plataforma para entrenar IA.
- **Se aplicarán medidas razonables para dificultar la recolección automática** de obras (por ejemplo, señales de exclusión y límites al acceso automatizado) y se irán reforzando con el tiempo.
- **Habrá un canal claro para reportar** usos indebidos de una obra, dentro y fuera de la plataforma.

**Una nota de honestidad:** ninguna medida puede garantizar protección total de lo que se publica en internet. Lo que sí podemos prometer es no participar nunca en ese uso, hacer lo posible por dificultarlo, ser transparentes sobre lo que hacemos y lo que no, y actuar cuando se detecten abusos.

## ¿Para quién es?

- Artistas de cualquier disciplina (ilustración, pintura, fotografía, música, danza, diseño, animación, escritura, artesanía y más) que quieren compartir su trabajo sin que se use para entrenar IA.
- Personas que están empezando y buscan feedback y apoyo.
- Creadores que quieren mostrar su proceso, no solo el resultado final.
- Aficionados y público que disfrutan descubrir y apoyar arte hecho por personas.

## ¿Qué se puede hacer en Trazo?

### Publicar contenido
Cada artista tiene un perfil propio donde puede compartir su obra: imágenes, texto y otros formatos creativos.

### Comunidades y grupos
Espacios temáticos donde los artistas se reúnen alrededor de una técnica, un estilo o un interés (por ejemplo, acuarela, música electrónica o ilustración digital) para conversar, compartir y colaborar.

### Videos cortos
Clips breves, al estilo de las redes de video actuales, para mostrar procesos creativos, avances de una obra, tutoriales rápidos o presentaciones de un trabajo terminado.

### Descubrimiento
Un feed para encontrar artistas y obras nuevas, y seguir a quienes más inspiran.

## Principios

- **El arte primero.** La plataforma debe resaltar el trabajo de los artistas, no ahogarlo en ruido.
- **Tu obra es tuya.** El contenido pertenece a quien lo crea y no se usa para entrenar IA.
- **Comunidad antes que métricas.** Importa más la conversación y el apoyo mutuo que la competencia por números.
- **Transparencia.** Decir con claridad qué se hace con el contenido y qué no, sin letra pequeña.
- **Un espacio seguro.** Reglas de comunidad claras y moderación desde el inicio.
- **Empezar pequeño.** Primero algo sencillo que funcione y que la gente quiera usar; después, crecer.

## Alcance del MVP

La primera versión busca validar la idea con una comunidad pequeña de artistas. Incluye lo esencial:

- [ ] Registro y perfil de artista
- [ ] Publicación de obras
- [ ] Creación de comunidades y grupos
- [ ] Videos cortos
- [ ] Feed básico para descubrir contenido
- [ ] Reportar y moderar contenido
- [ ] Términos de uso que prohíban el uso del contenido para entrenar IA
- [ ] Medidas básicas para dificultar la recolección automática de obras
- [ ] Canal para reportar usos indebidos de una obra

Fuera del alcance por ahora: recomendaciones personalizadas, monetización, mensajería privada y cualquier función que no sea necesaria para validar la idea.

## Tecnologías

Para el prototipo usamos herramientas con plan gratuito, que nos dejan construir rápido y sin costo mientras validamos la idea. Elegimos piezas estándar y fáciles de reemplazar para poder migrar sin reescribir todo si el proyecto crece.

| Capa | Tecnología | Para qué se usa |
|---|---|---|
| Interfaz | [React](https://react.dev/) + [Vite](https://vite.dev/) (JavaScript) | Pantallas y componentes de la app |
| Navegación | React Router | Rutas entre Inicio, Discover, Reels y Perfil |
| Instalable | PWA (app web instalable) | Que se pueda usar desde el celular sin tienda de apps |
| Base de datos | [Supabase](https://supabase.com/) (PostgreSQL) | Usuarios, publicaciones, comunidades, comentarios y reportes |
| Autenticación | Supabase Auth | Registro e inicio de sesión |
| Seguridad de datos | Row Level Security (RLS) de PostgreSQL | Cada persona solo ve y modifica lo que le corresponde |
| Imágenes y videos | [Cloudflare R2](https://developers.cloudflare.com/r2/) | Almacenamiento de archivos (compatible con la API de S3, sin costo por descarga) |
| Hospedaje | [Cloudflare](https://www.cloudflare.com/) (Workers con archivos estáticos) | Publicar la app web |
| Código y tareas | GitHub | Repositorio, issues y pull requests |

### Cómo evitamos quedar atados a un proveedor

- **Base de datos estándar.** Usamos PostgreSQL común, sin depender de funciones exclusivas de un proveedor.
- **Esquema en migraciones.** La estructura de la base de datos vive en archivos versionados dentro del repositorio (`supabase/migrations`), no solo en un panel web.
- **Archivos con API estándar.** El almacenamiento usa la API de S3, que casi cualquier alternativa también soporta.
- **Configuración fuera del código.** Direcciones y llaves se guardan en variables de entorno, nunca en el repositorio.
- **Copias de seguridad propias.** Hacemos respaldos periódicos de la base de datos, porque el plan gratuito no los incluye de forma automática.

### Seguridad y protección de las obras

Estas son las piezas técnicas con las que apoyamos el compromiso de no permitir entrenamiento de IA con la obra de los artistas. Recuerda que ninguna medida es absoluta (ver "Nuestro compromiso").

- Acceso al contenido solo con sesión iniciada, controlado con RLS.
- Bloqueo de rastreadores de IA en el borde de Cloudflare (requiere un dominio propio, pendiente).
- Archivo `robots.txt` y etiquetas `noai` / `noimageai` como señales de exclusión. Son señales voluntarias: respetarlas depende de quien rastrea.
- Límites de acceso automatizado y, más adelante, direcciones de imágenes firmadas con caducidad.

### Plan de crecimiento

Los planes gratuitos tienen límites de almacenamiento, tráfico y uso. Si Trazo tiene buena acogida, el plan es migrar por partes (base de datos, archivos y hospedaje) a infraestructura propia o de pago, aprovechando que usamos estándares abiertos.

## Preguntas abiertas

Cosas que el equipo debe decidir temprano:

- ¿Se permitirá publicar contenido generado con IA? ¿Con una etiqueta obligatoria, en secciones separadas o no se permitirá?
- ¿Cómo se verificará que quien publica una obra es su autor?
- ¿Qué proceso seguirá el equipo ante un reporte de uso indebido?

## Estado del proyecto

**En etapa de ideación y planeación.** Todavía no hay una versión usable.

## Hoja de ruta general

1. **Definir**: acordar la visión, el alcance del MVP, las reglas de la comunidad y la política sobre IA.
2. **Diseñar**: bocetar las pantallas y la experiencia principal.
3. **Construir**: desarrollar el MVP en ciclos cortos, con demos semanales.
4. **Probar**: invitar a un grupo reducido de artistas y recoger sus opiniones.
5. **Aprender y ajustar**: decidir los siguientes pasos según lo que se observe.

## Equipo y colaboración

Trazo se construye entre personas con distintos perfiles y niveles de experiencia. Todas las contribuciones son bienvenidas, no solo las técnicas: diseño, ideas, redacción, pruebas, contacto con artistas y organización de la comunidad.

Si quieres participar, habla con el equipo para ver en qué puedes aportar. Más adelante se agregará una guía de contribución con los pasos para colaborar.

## Licencia

Por definir.
