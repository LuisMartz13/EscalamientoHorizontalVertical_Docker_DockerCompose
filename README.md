# Escalamiento Horizontal y Vertical con Docker

## Descripción
Este proyecto demuestra el uso de escalamiento horizontal y vertical en una aplicación Node.js utilizando Docker y Nginx como balanceador de carga.

---

## Escalamiento Horizontal

Se implementó utilizando múltiples instancias del servicio web:

```bash
docker compose up --build -d --scale web=3
