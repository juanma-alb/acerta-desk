# ADR-001: Monolito Modular con Clean Architecture

**Estado:** `Aceptado`

## Contexto
AcertaDesk requiere gestionar usuarios, tickets, SLA, base de conocimiento, colas en segundo plano e integración con modelos de IA. Para un desarrollo individual con plazos acotados, una arquitectura distribuida de microservicios introduce sobrecarga operativa innecesaria (múltiples repositorios, redes, latencia y despliegue complejo).

## Opciones Evaluadas
1. **Microservicios:** Alta escalabilidad independiente, pero complejidad excesiva de infraestructura y mantenimiento para un equipo pequeño.
2. **Monolito tradicional en capas (MVC):** Rápido de iniciar, pero tiende a acoplar la lógica de negocio con el framework web y el ORM, dificultando los tests unitarios.
3. **Monolito Modular con Clean Architecture:** Un único despliegue con módulos desacoplados (`tickets`, `users`, `knowledge`, `ai`) divididos internamente en capas (`domain`, `application`, `infrastructure`, `http`).

## Decisión
Adoptar un **Monolito Modular con Clean Architecture**. Las dependencias apuntan siempre hacia adentro: las capas `domain` y `application` no importan librerías de infraestructura, ORMs ni SDKs de proveedores externos.

## Consecuencias
* **Positivas:** Permite testear reglas de negocio y casos de uso en milisegundos usando dobles de prueba (fakes/mocks) sin levantar base de datos ni consumir créditos de API de IA. Facilita extraer un módulo a un servicio independiente en el futuro si fuera necesario.

* **Negativas:** Requiere mayor disciplina inicial al definir interfaces (puertos) y mapeadores entre entidades de dominio y modelos de persistencia.