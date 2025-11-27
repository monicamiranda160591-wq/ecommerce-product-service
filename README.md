# 🛒 ecommerce-product-service

- El servicio administra todo el catálogo de productos del ecommerce.
- Se encarga de crear y listar productos y categorías.
- Además, publica eventos en Kafka para notificar a los demás servicios cuando un producto es creado.

## Funciones principales

- CRUD completo de productos

- Gestión de categorías

- Validación de datos mediante DTOs y Bean Validation

- Publicación de eventos en Kafka:

	- ecommerce.products.created

- Responsabilidad dentro de la arquitectura

	- Provee la información base del catálogo para todos los demás servicios, asegurando que los productos estén correctamente registrados y disponibles en el sistema de microservicios.