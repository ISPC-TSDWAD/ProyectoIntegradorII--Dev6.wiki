# Arquitectura del Sistema

## Stack Tecnológico
* **Backend:** Django 6.0 + Django Rest Framework (Python).
* **Frontend:** Angular 18 (Signals & Standalone Components).
* **Base de Datos:** MySQL con persistencia relacional.

## Seguridad y Entorno
* **Variables de Entorno:** Uso de archivos `.env` para proteger credenciales de BD (Gestionado por Roni Duncan).
* **CORS:** Configuración de políticas de intercambio de recursos entre el puerto 4200 (Angular) y 8000 (Django).
* **Previsualización:** Inyección dinámica de CSS institucional para emular el entorno de Canvas LMS.