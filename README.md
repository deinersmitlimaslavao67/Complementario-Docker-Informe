# 🐳 Despliegue de Aplicaciones y Servicios en Contenedores Docker — Informe y Proyecto Final

Repositorio integral de evidencias, prácticas guiadas, trabajos autónomos y **Proyecto Final multicontenedor con Docker Compose** del curso complementario **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA Regional Huila · CIES · Ficha `3663942`).

Incluye el proyecto **Tienda TechSENA de Deiner Limas** (*Ruta B: Tienda SENA personalizada + Adminer*), desplegable tanto en modo desarrollo (`compose.yaml`) como en modo servidor de producción sin código fuente (`compose.prod.yaml`) usando imágenes publicadas en Docker Hub.

---

## 📋 Requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (o Docker Engine + Docker Compose v2)
- Git (opcional, para clonar el repositorio)

> No es necesario instalar Node.js, React, Nginx ni MySQL en el equipo anfitrión.

---

## 📂 Estructura del repositorio

```text
Complementario-Docker-Informe/
├── Informe_Complementario_Docker_Deiner_Limas.pdf   # Informe unificado completo (Semanas 1 a 4 · 110 págs.)
├── ProyectoFinal_Limas_Deiner.pdf                   # Documento oficial de entrega del Proyecto Final
├── Video_ProyectoFinal_Limas_Deiner.mp4             # Video demostrativo del despliegue y persistencia (2m 07s)
├── Semana4_Practica1_Docker_Compose_Deiner_Limas.docx
├── Semana4_Practica2_Despliegue_Deiner_Limas.docx
├── tienda-sena-v2/
│   └── tienda-sena/                                 # Proyecto Final (Ruta B · 4 servicios)
│       ├── frontend/                                # React + Vite + Nginx (Dockerfile multi-etapa)
│       ├── backend/                                 # Node.js 20 + Express + MySQL (Dockerfile optimizado)
│       ├── .github/workflows/docker.yml             # Workflow CI/CD con GitHub Actions
│       ├── compose.yaml                             # Orquestación: web, api, db y adminer
│       ├── .env.example                             # Plantilla de variables de entorno
│       ├── .gitignore                               # Excluye .env, node_modules y dist
│       └── README.md
├── servidor-tienda/                                 # Simulación de servidor real (sin código fuente)
│   └── compose.prod.yaml                            # Despliegue con imágenes publicadas en Docker Hub
├── mipagina/                                        # Página estática de práctica (Semana 1 / 3)
└── guias/                                           # Guías oficiales del curso (Semanas 1 a 4)
```

---

## 🚀 Cómo desplegar la aplicación

### Opción A · Proyecto Final completo (Desarrollo / Local con `compose.yaml`)

1. **Clonar el repositorio y entrar a la carpeta del proyecto:**
   ```bash
   git clone https://github.com/deinersmitlimaslavao67/Complementario-Docker-Informe.git
   cd Complementario-Docker-Informe/tienda-sena-v2/tienda-sena
   ```
2. **Crear el archivo `.env` a partir de la plantilla `.env.example`:**
   ```bash
   cp .env.example .env
   ```
   Edita `.env` con tus propios valores (por ejemplo `DB_PASSWORD` y `TIENDA_NOMBRE`).
3. **Construir y levantar todos los servicios con un solo comando:**
   ```bash
   docker compose up -d --build
   ```
4. **Verificar que todos los contenedores estén arriba y MySQL en estado `healthy`:**
   ```bash
   docker compose ps
   ```
5. **Abrir en el navegador:**
   - **Tienda TechSENA (Frontend):** http://localhost:8080
   - **API Healthcheck (Backend):** http://localhost:3000/api/health
   - **Adminer (Cliente web MySQL):** http://localhost:8081  
     *(Motor: MySQL · Servidor: `db` · Usuario: `root` · Contraseña: la definida en `.env` · Base de datos: `tienda`)*

---

### Opción B · Despliegue tipo servidor real (sin código fuente con `compose.prod.yaml`)

1. Entrar a la carpeta del servidor simulado y crear/ajustar el archivo `.env` con `DOCKERHUB_USER=limasdeinerxd1234` y una contraseña segura:
   ```bash
   cd Complementario-Docker-Informe/servidor-tienda
   ```
2. Descargar las imágenes desde Docker Hub y levantar los servicios:
   ```bash
   docker compose -f compose.prod.yaml pull
   docker compose -f compose.prod.yaml up -d
   ```
3. Abrir en el navegador: http://localhost:8090 *(puerto configurable a `80:80` si el puerto 80 está libre en el servidor)*.

---

## 🧩 Servicios y puertos (Proyecto Final)

| Servicio | Imagen / Compilación | Puerto | Descripción |
| :--- | :--- | :--- | :--- |
| `web` | `./frontend` (`limasdeinerxd1234/web-tienda:3.0`) | `8080:80` | SPA React + Vite compilada en multi-etapa y servida con `nginx:1.27-alpine` |
| `api` | `./backend` (`limasdeinerxd1234/api-tienda:3.0`) | `3000:3000` | API REST en `node:20-alpine` + Express v3.0 conectada por DNS interno (`DB_HOST=db`) |
| `db` | `mysql:8.4` | Interno (`3306`) | Base de datos persistente en volumen nombrado `datos:/var/lib/mysql` con `healthcheck` |
| `adminer` | `adminer` | `8081:8080` | Administrador web de la base de datos MySQL |

### Buenas prácticas aplicadas
- **Seguridad:** el puerto `3306` de MySQL no se expone al exterior; las credenciales se gestionan mediante `.env` (excluido en `.gitignore`).
- **Orden de arranque controlado:** `api` y `adminer` usan `depends_on` con `condition: service_healthy` sobre `db` (`mysqladmin ping`).
- **Persistencia:** los registros sobreviven a `docker compose down` y `docker compose up -d` gracias al volumen nombrado `datos`.
- **Recuperación automática:** todos los servicios tienen política `restart: unless-stopped`.
- **Imágenes optimizadas:** bases Alpine fijadas por versión, `.dockerignore` y compilación multi-etapa en el frontend.

---

## 📦 Imágenes en Docker Hub

- **Backend (`api-tienda`):** https://hub.docker.com/r/limasdeinerxd1234/api-tienda *(etiquetas `2.0`, `2.1`, `3.0`)*
- **Frontend (`web-tienda`):** https://hub.docker.com/r/limasdeinerxd1234/web-tienda *(etiquetas `2.0`, `3.0`)*
- **Perfil público:** https://hub.docker.com/u/limasdeinerxd1234

---

## 🛠️ Comandos útiles de operación

```bash
# Ver estado de los servicios y healthcheck
docker compose ps

# Ver logs de la API en vivo
docker compose logs -f api

# Detener y eliminar contenedores/red SIN borrar los datos de MySQL
docker compose down

# Reiniciar todo desde cero (¡ADVERTENCIA: elimina también el volumen de datos!)
docker compose down -v
```

---

## 👤 Autor

- **Aprendiz:** Deiner Smit Limas Lavao
- **Programa de formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)
- **Ficha de origen:** `3407799`
- **Curso complementario:** Despliegue de Aplicaciones y Servicios en Contenedores Docker — Ficha `3663942`
- **Instructora:** Karol Correa · SENA Regional Huila · Centro de la Industria, la Empresa y los Servicios (CIES)
- **Neiva, Huila · Colombia · 2026**
