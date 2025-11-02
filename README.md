
---

## 🧾 **README 2 — Versión Técnica / Breve para GitHub**

```markdown
# Sistema de Contenidos Audiovisuales

Proyecto de Programación Orientada a Objetos (POO) desarrollado en Java.  
Modela distintos tipos de contenidos audiovisuales (películas, series, documentales, cortometrajes y videos educativos) y sus relaciones con actores, temporadas e investigadores.

## Estructura del Proyecto
- **ContenidoAudiovisual**: clase base con atributos comunes.
- **Pelicula**: hereda de ContenidoAudiovisual, tiene asociación con Actor.
- **SerieDeTV**: hereda de ContenidoAudiovisual, compuesta por Temporada.
- **Documental**: hereda de ContenidoAudiovisual, contiene un Investigador.
- **Cortometraje**: subclase que añade atributos `director` y `premiado`.
- **VideoEducativo**: subclase con atributos `tema`, `autor` y `nivelDificultad`.
- **Actor**, **Temporada**, **Investigador**: clases asociadas o compuestas con las anteriores.
- **Main**: clase ejecutable que crea objetos y prueba las relaciones entre clases.

## Relaciones Entre Clases
- **Herencia:** Pelicula, SerieDeTV, Documental, Cortometraje, VideoEducativo → ContenidoAudiovisual.  
- **Asociación:** Actor ↔ Pelicula / Cortometraje.  
- **Composición:** SerieDeTV → Temporada, Documental → Investigador.

## Ejecución
1. Clona el repositorio:
   ```bash
   git clone https://github.com/tuUsuario/poo-contenido-audiovisual.git
