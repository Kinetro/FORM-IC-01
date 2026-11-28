# Notas de investigación — 28-11-2026

## Caso Spotify
Fuente primaria: https://engineering.atspotify.com/2021/10/changing-the-wheels-on-a-moving-bus-spotify-event-delivery-migration (Flavio Santos y Robert Stephenson, 20-10-2021).

- Antes del rediseño, el tráfico máximo había pasado de 1,5 a casi 8 millones de eventos por segundo; el volumen diario rondaba 70 TB. No son mediciones posteriores a la migración.
- Más de 600 tipos de eventos debían migrarse. El sistema anterior almacenaba eventos en disco antes de remitirlos, dificultando el escalado automático.
- El nuevo diseño separa definición de esquemas y recepción/procesamiento de eventos. La API receptora admite reenvíos desde clientes; los identificadores permiten deduplicar durante semanas. Dataflow reemplaza el procesamiento Hadoop/Dataproc.
- La migración gradual empleó un exportador de datos antiguos y adoptantes tempranos. No se garantiza entrega universal exactamente una vez.

## Fuentes académicas
- Laigner et al. (2026), DOI 10.1145/3776581. Metadatos contrastados con https://researchprofiles.ku.dk/en/publications/an-empirical-study-on-challenges-of-event-management-in-microserv/ y https://conf.researchr.org/details/fse-2026/fse-2026-journal-first/13/An-Empirical-Study-on-Challenges-of-Event-Management-in-Microservice-Architectures. Apoya el análisis de esquemas, orden y trazabilidad.
- Dyjach y Plechawska-Wójcik (2024), DOI 10.35784/jcsi.6084, ficha editorial https://ph.pollub.pl/index.php/jcsi/article/view/6084. Compara latencia y rendimiento de tres brokers; no mide Spotify.
- Los DOI coinciden con las fichas consultadas; el acceso directo al resolvedor doi.org no estuvo disponible. Pendiente confirmar resolución directa.
