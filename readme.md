# Plataforma de reservas de hoteles (microservicios)

App tipo Booking para buscar hoteles, ver su información y reservar, construida con una **arquitectura de microservicios en Go** y un frontend en **React**. Todo el sistema se levanta con **Docker Compose**.

Proyecto de Arquitectura de Software II (Universidad Católica de Córdoba, 2024), hecho en equipo.

## Arquitectura

| Servicio | Qué hace | Tecnología |
|---|---|---|
| `users-api` | Usuarios, login y tokens JWT | Go, MySQL, Memcached |
| `hotels-api` | Alta, edición y consulta de hoteles; publica cada cambio en una cola | Go, MongoDB, RabbitMQ |
| `search-api` | Búsqueda de hoteles; se mantiene actualizada consumiendo la cola | Go, Solr, RabbitMQ |
| `frontend_hoteles` | Interfaz web para clientes y panel de administración | React |
| `nginx` | Balanceo de carga entre dos instancias de `users-api` | Nginx |

Cuando se crea o modifica un hotel, `hotels-api` publica un mensaje en **RabbitMQ** y `search-api` actualiza el índice de **Solr**. Así la búsqueda queda sincronizada sin que los servicios dependan uno del otro.

## Cómo correrlo

```bash
docker compose up
```

Levanta MySQL, MongoDB, Memcached, RabbitMQ, Solr, los tres servicios, Nginx y el frontend. En `Hotels.postman_collection.json` está la colección de Postman para probar los endpoints.

## Equipo

Proyecto desarrollado en equipo con Ignacio Aguirre e Iván Arrieta. Mis aportes principales:

- Funcionalidad de **reservas de hoteles**.
- **Balanceo de carga con Nginx** entre dos instancias de `users-api`.
- Configuración de **Docker Compose** y de la conexión a **MySQL**.
- **Tests** de `users-api` y estilos del panel de administración.
