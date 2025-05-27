# 📘 Inicio

## Nombre del Proyecto:
Sistema de Transacción Segura con Token Dinámico usando Docker

Resumen:
Este proyecto simula un sistema de autenticación basado en tokens dinámicos para validar transacciones entre un cliente y un servidor. Usa contenedores Docker y se orquesta mediante Docker Compose. Las imágenes están almacenadas en Docker Hub, y el código fuente se gestiona desde GitHub.

## ⚙️Arquitectura del Sistema

![Clave Dinamica Segura drawio](https://github.com/user-attachments/assets/5b9df0f5-7818-47ae-940f-c4b61de5f563)

## 🐳Contenedores

###  Cliente

Imagen: silvy6/cliente_dockerfile

Función: Genera y envía una transacción con token dinámico.

Basado en: client.py

### Servidor

Imagen: silvy6/servidor_dockerfile

Función: Recibe transacciones y valida el token.

Basado en: server.py

## Red compartida

transaccion_net: Red bridge interna para permitir la comunicación entre los contenedores.

## 🛠️  Instalación y Ejecución
### Clona el repositorio:


git clone https://github.com/Silvy66/Dynamic_Token_system.git

Ejecuta el sistema con imágenes de Docker Hub: cliente.py y servidor.py

### docker compose up
Asegúrate de que Docker esté instalado y corriendo en tu máquina.

## 📂 Estructura del Repositorio

dynamic_token_system/
│
├── client/
│   ├── client.py
│   ├── Dockerfile
│   └── ...
├── server/
│   ├── server.py
│   ├── Dockerfile
│   └── ...
├── shared/
│   └── config.py  
├── docker-compose.yml
└── README.md

## 🔐 Seguridad del Token
El token dinámico se genera con algoritmos criptográficos (ej. SHA256 + timestamp).

En el servidor se verifica que el token siga las reglas del sistema dinámico (válido solo por cierto tiempo o sesión).

## 📦  Publicación en Docker Hub
Imágenes disponibles públicamente:

silvy6/cliente_dockerfile

silvy6/servidor_dockerfile

Puedes actualizarlas desde local usando:


docker build -t silvy6/cliente_dockerfile ./client
docker push silvy6/cliente_dockerfile

### 📈 Posibles mejoras
Agregar autenticación mutua.

Registrar transacciones aceptadas/rechazadas en una base de datos.

Añadir capa de cifrado (SSL) al socket.

Convertir a microservicios REST con Flask o FastAPI.

GitHub: @Silvy66