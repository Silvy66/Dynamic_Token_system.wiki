<html>
<body>
<!--StartFragment--><h2 data-start="195" data-end="225"> 


# 📘 Inicio
###  Nombre del Proyecto:
###  Sistema de Transacción Segura con Token Dinámico usando Docker

Resumen:
Este proyecto simula un sistema de autenticación basado en tokens dinámicos para validar transacciones entre un cliente y un servidor. Usa contenedores Docker y se orquesta mediante Docker Compose. Las imágenes están almacenadas en Docker Hub, y el código fuente se gestiona desde GitHub.<br>

⚙️ Arquitectura del Sistema</h2>
<p data-start="227" data-end="488">Este sistema simula una transacción segura entre un cliente y un servidor utilizando claves dinámicas generadas y verificadas a través de tokens. Todo el entorno se ejecuta en contenedores Docker para facilitar la portabilidad, el despliegue y la escalabilidad.</p>
<hr data-start="490" data-end="493">
<h3 data-start="495" data-end="525">🧩 Componentes Principales</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Componente<br> 
Descripción

Cliente (cliente.py):  Simula una aplicación cliente que inicia una transacción con un token dinámico.<br>
Servidor (server.py):  Recibe la transacción y verifica la validez del token antes de aceptarla o rechazarla.<br>
shared/config.py : Contiene funciones para generar y verificar tokens seguros.
Docker Compose : Orquesta el entorno completo, creando la red y lanzando los servicios en contenedores.<br>
Docker Hub:  Fuente de imágenes preconstruidas del cliente y servidor (silvy6/cliente_dockerfile, silvy6/servidor_dockerfile).<br>
GitHub: Repositorio principal donde vive el código fuente y el archivo docker-compose.yml.


## ⚙️Arquitectura del Sistema

![Clave Dinamica Segura drawio](https://github.com/user-attachments/assets/5b9df0f5-7818-47ae-940f-c4b61de5f563)


🔒 Seguridad
La autenticación se basa en tokens dinámicos generados por el cliente e inmediatamente verificados por el servidor. Los tokens pueden basarse en hash, HMAC o claves RSA, según la configuración.

📡 Redes y Comunicación
Docker Compose crea una red tipo bridge que permite a los contenedores comunicarse por su nombre. Así, el cliente se conecta al servidor usando socket.connect(("servidor", 5000)).

🧠 Diseño del Token Dinámico
El sistema emplea tokens únicos generados dinámicamente por el cliente para cada transacción. Esta arquitectura previene ataques de repetición (replay attacks) y asegura que cada operación tenga autenticación unívoca.

Ejemplo de Token

import secrets
def generar_token():
    return secrets.token_hex(32)
Proceso de Verificación
En el servidor:


def verificar_token(token):
    return token is not None and len(token) == 64
Puedes reemplazar esta lógica por HMAC o firmas digitales para mayor robustez.

<html>
<body>
<!--StartFragment--><h2 data-start="1128" data-end="1156">🔧 Infraestructura Docker</h2>
<ul data-start="1158" data-end="1485">
<li data-start="1158" data-end="1225">
<p data-start="1160" data-end="1225"><strong data-start="1160" data-end="1178">Docker Compose</strong> gestiona toda la orquestación de contenedores.</p>
</li>
<li data-start="1226" data-end="1343">
<p data-start="1228" data-end="1343"><strong data-start="1228" data-end="1269">Red personalizada (<code data-start="1249" data-end="1266">transaccion_net</code>)</strong> asegura que cliente y servidor puedan comunicarse por nombre de servicio.</p>
</li>
<li data-start="1344" data-end="1485">
<p data-start="1346" data-end="1420"><strong data-start="1346" data-end="1367">Imágenes públicas</strong> del servidor y cliente están alojadas en Docker Hub:</p>
<ul data-start="1423" data-end="1485">
<li data-start="1423" data-end="1452">
<p data-start="1425" data-end="1452"><code data-start="1425" data-end="1452">silvy6/cliente_dockerfile</code></p>
</li>
<li data-start="1455" data-end="1485">
<p data-start="1457" data-end="1485"><code data-start="1457" data-end="1485">silvy6/servidor_dockerfile</code></p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="1487" data-end="1582">
<p data-start="1489" data-end="1582">Al ejecutar <code data-start="1501" data-end="1520">docker compose up</code>, Compose descarga las imágenes y crea la red automáticamente.</p>
</blockquote>
<hr data-start="1584" data-end="1587">
<h2 data-start="1589" data-end="1614">📋 Variables y Puertos</h2>
<ul data-start="1616" data-end="1797">
<li data-start="1616" data-end="1676">
<p data-start="1618" data-end="1676"><strong data-start="1618" data-end="1629">Cliente</strong> no expone puertos (usa <code data-start="1653" data-end="1665">depends_on</code> y la red).</p>
</li>
<li data-start="1677" data-end="1797">
<p data-start="1679" data-end="1797"><strong data-start="1679" data-end="1691">Servidor</strong> expone el puerto <code data-start="1709" data-end="1715">5000</code>, el cual es accesible para otros contenedores dentro de la red <code data-start="1779" data-end="1796">transaccion_net</code>.</p>
</li>
</ul>
<hr data-start="1799" data-end="1802">
<h2 data-start="1804" data-end="1838">✅ Ventajas de esta Arquitectura</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Ventaja <br> Descripción

Portabilidad: El sistema se puede ejecutar en cualquier máquina con Docker instalado.
Escalabilidad: Se pueden lanzar múltiples instancias del cliente para simular carga.
Aislamiento: Cada componente corre en su propio contenedor.
Seguridad Extendible: Es posible integrar TLS, JWT o firmas digitales.
Automatización futura (CI/CD): Puedes conectar GitHub con DockerHub para actualizar imágenes automáticamente.<br>

📊 Posible Mejora
Reemplazar la conexión con sockets por un API REST (Flask, FastAPI).

Agregar persistencia (base de datos) para registrar transacciones.

Implementar rotación de claves dinámicas cada X minutos.<br>
GitHub: @Silvy66

</div></div><!--EndFragment-->
</body>
</html>

</div></div><!--EndFragment-->
</body>
</html>
