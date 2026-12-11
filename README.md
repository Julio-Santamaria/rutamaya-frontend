# RutaMaya · Frontend

Interfaz web de la Terminal de Autobuses RutaMaya: HTML, CSS y JavaScript sin frameworks,
servida por Nginx. Proyecto ordinario de Administración de Bases de Datos.

- API: https://github.com/Julio-Santamaria/rutamaya-api

## Cómo levantarlo

Nginx sirve la página y reenvía `/api/` al servicio `api:3000`, así que se levanta junto con la API
y la base de datos usando el `docker-compose.yml` de la entrega:

```powershell
docker compose up -d --build
```

Abre **http://localhost:8090**.

## Estructura

```
├── Dockerfile        # nginx:1.27-alpine
├── nginx.conf        # sirve /public y hace proxy de /api/ hacia http://api:3000
└── public/
    ├── index.html
    ├── styles.css
    └── app.js
```

## Pantallas

| Pestaña | Qué permite |
|---------|-------------|
| Comprar boletos | Buscar corridas por origen y destino, elegir asiento en el mapa por tramo, aplicar descuento y pagar. Documentar equipaje |
| Mis boletos | Consultar por folio, cambiar asiento o tramo, cambiar de horario a otra corrida, cancelar con reembolso parcial |
| Operación | Programar corridas, asignar conductores, unidad y andenes, registrar horas reales y cancelar corridas |
| Equipaje | Buscar por talón, cambiar el estado y ver el historial de auditoría |

El panel **Respuestas de la API** muestra cada petición: en verde las exitosas y en rojo
“BLOQUEADO POR TRIGGER” cuando un trigger rechaza la operación. Los interruptores
**Modo prueba de trigger** permiten elegir asientos ocupados para provocar el bloqueo.
