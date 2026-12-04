# ADR-002: NestJS como Framework de Backend

**Estado:** `Aceptado`

## Contexto
El backend de AcertaDesk necesita exponer una API REST tipada, manejar autenticación basada en sesiones, procesar colas de trabajos con BullMQ, emitir eventos en tiempo real vía WebSockets y generar documentación OpenAPI.

## Opciones Evaluadas
1. **Express:** Minimalista y conocido, pero requiere configurar manualmente inyección de dependencias, estructura modular, validación y documentación Swagger.
2. **Fastify:** Excelente rendimiento y bajo overhead, pero exige armar desde cero la arquitectura modular y el contenedor de dependencias.
3. **NestJS:** Framework progresivo sobre Node.js y TypeScript con arquitectura modular nativa, inyección de dependencias integrada y módulos oficiales para BullMQ, WebSockets y Swagger.

## Decisión
Seleccionar **NestJS** como framework principal del backend (`apps/api`).

## Consecuencias
* **Positivas:** Alineación directa con el stack tecnológico del desarrollador y estándares empresariales. Su sistema de inyección de dependencias facilita implementar los puertos y adaptadores de Clean Architecture sin librerías externas.
* **Negativas:** Mayor cantidad de archivos boilerplate por módulo (controladores, módulos, proveedores) en comparación con microframeworks.