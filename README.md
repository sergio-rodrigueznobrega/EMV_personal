\# 🚀 EMV Python/PostgreSQL: Entorno Mínimo Viable de Desarrollo



Este repositorio contiene un Entorno Mínimo Viable (EMV) para el desarrollo de proyectos basados en Python que requieren una base de datos relacional PostgreSQL. El entorno está orquestado mediante Docker Compose, lo que garantiza una puesta en marcha rápida y portátil.



\## 📦 1. Componentes del Entorno



El EMV consta de dos servicios interconectados:



\* 'app': Contenedor basado en Python (python:3.11-slim) para ejecutar el código de la aplicación.

\* 'db': Contenedor basado en PostgreSQL (postgres:15-alpine) para la persistencia de datos.



\### Archivo docker-compose.yml Utilizado



A continuación, se muestra el archivo docker-compose.yml generado con IA y ajustado para robustez:



version: '3.8'



services:

&nbsp; # Servicio de Aplicación Python

&nbsp; app:

&nbsp;   image: python:3.11-slim

&nbsp;   ports:

&nbsp;     - "8000:8000"

&nbsp;   volumes:

&nbsp;     - .:/usr/src/app

&nbsp;   working\_dir: /usr/src/app

&nbsp;   

&nbsp;   # Dependencia: Espera a que el servicio 'db' esté completamente saludable

&nbsp;   depends\_on:

&nbsp;     db:

&nbsp;       condition: service\_healthy # Ajuste para prevenir fallos de conexión por timing

&nbsp;     

&nbsp;   # Comando para mantener el contenedor activo para desarrollo

&nbsp;   command: tail -f /dev/null



&nbsp; # Servicio de Base de Datos PostgreSQL

&nbsp; db:

&nbsp;   image: postgres:15-alpine

&nbsp;   environment:

&nbsp;     POSTGRES\_USER: devuser

&nbsp;     POSTGRES\_PASSWORD: devpassword

&nbsp;     POSTGRES\_DB: mydb

&nbsp;   volumes:

&nbsp;     - postgres\_data:/var/lib/postgresql/data/

&nbsp;     

&nbsp;   # Healthcheck para determinar cuándo la DB está lista para aceptar conexiones

&nbsp;   healthcheck:

&nbsp;     test: \["CMD-SHELL", "pg\_isready -U devuser -d mydb"]

&nbsp;     interval: 5s

&nbsp;     timeout: 5s

&nbsp;     retries: 5



\# Definición del Volumen Persistente

volumes:

&nbsp; postgres\_data:



\## ✅ 2. Requisitos Previos



Para iniciar el entorno, debes tener instaladas las siguientes herramientas:



\* Docker

\* Docker Compose



\## 🛠️ 3. Configuración e Inicio



\### Comandos de Gestión del Entorno



| Acción | Comando | Notas |

| :--- | :--- | :--- |

| \*\*Iniciar el Entorno\*\* | docker compose up -d | Levanta todos los servicios en modo demonio. |

| \*\*Detener el Entorno\*\* | docker compose down | Detiene y elimina los contenedores (mantiene los datos). |

| \*\*Limpieza Total\*\* | docker compose down -v | Detiene, elimina contenedores y elimina los datos persistentes (postgres\_data). |



\## 🔗 4. Conexión a Servicios



\### Aplicación Python ('app')



El servicio 'app' expone el puerto 8000 del contenedor al puerto 8000 de la máquina anfitriona:



\* \*\*URL de Desarrollo:\*\* http://localhost:8000



\### Base de Datos PostgreSQL ('db')



La aplicación debe usar el nombre del servicio como host para la conexión interna (red implícita de Docker Compose).



| Parámetro | Valor |

| :--- | :--- |

| \*\*Host\*\* | db (Usado por 'app' para la conexión interna) |

| \*\*Puerto\*\* | 5432 |

| \*\*Usuario\*\* | devuser |

| \*\*Contraseña\*\* | devpassword |

| \*\*Base de Datos\*\* | mydb |



\## ⚙️ 5. Uso de Python y Comandos Útiles



El contenedor 'app' permanece activo, permitiendo ejecutar comandos de desarrollo con 'docker compose exec app'.



\* \*\*Instalar Dependencias:\*\*

&nbsp;   docker compose exec app pip install -r requirements.txt

\* \*\*Ejecutar un Script de Python (e.g., prueba de conexión):\*\*

&nbsp;   docker compose exec app python my\_script.py

\* \*\*Abrir un Shell Bash en el contenedor:\*\*

&nbsp;   docker compose exec app bash



