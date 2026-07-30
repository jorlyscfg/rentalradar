# Project Atlas - Documento Fundacional de Arquitectura

Versión 1.0

## 1. Visión

Construir una plataforma de inteligencia de mercado basada exclusivamente en datos públicos. La aplicación es una interfaz; el activo real es un grafo vivo de conocimiento alimentado continuamente.

## 2. Filosofía

No construir una app de renta vacacional, sino un motor capaz de descubrir, relacionar, actualizar e interpretar datos públicos para responder qué ocurre en el mercado y qué debería hacer cada usuario.

## 3. Objetivos

- Descubrir entidades automáticamente.
- Mantener información actualizada.
- Detectar cambios.
- Generar eventos.
- Resolver identidades.
- Construir un grafo.
- Producir inteligencia accionable.

## 4. Principios

- Solo datos públicos.
- Todo dato tiene origen, fecha, evidencia y confianza.
- Nunca perder historial.
- Separar observaciones de inferencias.
- Todo cambio genera un evento.

## 5. Arquitectura Conceptual

Fuentes → Discovery → Extracción → Normalización → Observaciones → Resolución de Entidades → Estado Consolidado → Grafo → Eventos → Motor de Inteligencia → API → Aplicación.

## 6. Modelo de Datos

Raw, Observaciones, Estado Consolidado e Inferencias.

## 7. Eventos

Ejemplos: listing.created, listing.price_changed, manager.changed, entity.merged.

## 8. Stack Inicial

Python, FastAPI, PostgreSQL+PostGIS, Neo4j (o Apache AGE), MinIO/S3, Temporal, Playwright, Crawlee, Redis, Next.js.

## 9. Hermes

Hermes actúa como Control Plane: supervisa, aprende, crea automatizaciones, detecta fallos y coordina agentes. No almacena la verdad del negocio.

## 10. Workers

Scrapers deterministas responsables de extracción, parsing, normalización y almacenamiento.

## 11. MVP

Primera ciudad: Playa del Carmen. Objetivo: construir el gemelo digital más completo posible del mercado utilizando únicamente datos públicos.
