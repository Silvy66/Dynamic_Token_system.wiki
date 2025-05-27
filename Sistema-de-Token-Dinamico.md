Welcome to the Dynamic_Token_system wiki!
![Diagrama de arquitectura Sistema dinámico de tokens](![Clave Dinamica Segura drawio](https://github.com/user-attachments/assets/5b9df0f5-7818-47ae-940f-c4b61de5f563))

El desarrollador clona el proyecto desde GitHub.

Ejecuta docker compose up sin build, usando imágenes ya publicadas en DockerHub.

Docker Compose descarga las imágenes cliente y servidor desde DockerHub.

Los contenedores levantan los servicios y se comunican internamente.

El sistema usa código compartido (shared/config.py) para generar y validar tokens dinámicos.