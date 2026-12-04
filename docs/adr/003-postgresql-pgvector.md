# ADR-003: PostgreSQL con extensión pgvector para RAG

**Estado:** `Aceptado`

## Contexto
La funcionalidad de respuestas sugeridas (RAG) necesita almacenar fragmentos de artículos de la base de conocimiento junto con sus embeddings y realizar búsquedas por similitud semántica.

## Opciones Evaluadas
1. **Base de datos vectorial dedicada:** Optimizada para millones de vectores, pero suma un servicio externo más para mantener, sincronizar y desplegar.

2. **PostgreSQL + extensión pgvector:** Permite almacenar datos relacionales y vectores en la misma base de datos, manteniendo consistencia transaccional y un único entorno Docker.

## Decisión
Utilizar **PostgreSQL con la extensión `pgvector`** gestionado mediante Prisma.

## Consecuencias
* **Positivas:** Reduce la complejidad de infraestructura local con un solo contenedor de base de datos en Docker Compose y evita problemas de desincronización entre los artículos y sus embeddings.

* **Negativas:** Para escalas masivas de decenas de millones de vectores requeriría ajuste fino de índices, aunque cubre con holgura el volumen esperado de una mesa de ayuda B2B.