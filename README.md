# 📦 Backend Gestión de Inventario

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.6-brightgreen)
![Java](https://img.shields.io/badge/Java-21-orange)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Latest-blue)
![Docker](https://img.shields.io/badge/Docker-Supported-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 🚀 Sistema Completo de Gestión de Inventario

Backend robusto y escalable para la gestión integral de inventarios, desarrollado con **Spring Boot 3.5.6** y **Java 21**. Este sistema proporciona una solución completa para el control de productos, ventas, compras, cajas, usuarios y mucho más.

### ✨ Características Principales

- 🔐 **Autenticación JWT** - Sistema de seguridad robusto con tokens JWT
- 👥 **Gestión de Usuarios** - Control de usuarios con roles y permisos
- 📦 **Control de Productos** - Gestión completa del catálogo de productos
- 🏷️ **Categorías** - Organización de productos por categorías
- 👤 **Clientes** - Gestión de base de datos de clientes
- 🏢 **Proveedores** - Control de proveedores y relaciones comerciales
- 💰 **Ventas** - Sistema completo de gestión de ventas
- 🛒 **Compras** - Control de compras a proveedores
- 💵 **Métodos de Pago** - Gestión de diferentes formas de pago
- 📊 **Informes** - Generación de reportes en PDF
- 🏧 **Caja** - Control de sesiones de caja y arqueos
- 📈 **Stock** - Gestión de inventario y control de stock
- 🐳 **Docker** - Soporte completo para contenedores Docker

## 🛠️ Tecnologías Utilizadas

- **Java 21** - Última versión de Java
- **Spring Boot 3.5.6** - Framework principal
- **Spring Data JPA** - Persistencia de datos
- **Spring Security** - Seguridad y autenticación
- **PostgreSQL** - Base de datos relacional
- **JWT (JSON Web Tokens)** - Autenticación basada en tokens
- **Lombok** - Reducción de código boilerplate
- **iText 7** - Generación de documentos PDF
- **Maven** - Gestión de dependencias
- **Docker** - Contenedores y despliegue

## 📋 Requisitos Previos

- Java 21 o superior
- Maven 3.6+
- PostgreSQL 13+
- Docker (opcional, para despliegue con contenedores)

## 🚀 Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone https://github.com/OctavioRamirez10/Backend-Gestion-Inventario.git
cd Backend-Gestion-Inventario
```

### 2. Configurar la Base de Datos

#### Opción A: PostgreSQL Local

Crea una base de datos PostgreSQL llamada `gestion_inventario2`:

```sql
CREATE DATABASE gestion_inventario2;
```

#### Opción B: Docker (Recomendado)

```bash
docker-compose up -d
```

Esto iniciará tanto la base de datos como la aplicación.

### 3. Configurar las Credenciales

Edita el archivo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gestion_inventario2
spring.datasource.username=usuario1
spring.datasource.password=usuario123

jwt.secret=myVerySecretJWTKeyForInventorySystemThatNeedsToBeAtLeast256BitsLong
jwt.expiration=3600000

server.port=8080
```

### 4. Compilar y Ejecutar

#### Con Maven:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

#### Con Docker:

```bash
docker-compose up --build
```

### 5. Acceder a la Aplicación

La aplicación estará disponible en: `http://localhost:8080`

## 📚 API Endpoints

### Autenticación
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/register` - Registrar usuario

### Productos
- `GET /api/productos` - Listar todos los productos
- `POST /api/productos` - Crear nuevo producto
- `PUT /api/productos/{id}` - Actualizar producto
- `DELETE /api/productos/{id}` - Eliminar producto
- `GET /api/productos/agotados` - Productos agotados

### Ventas
- `GET /api/ventas` - Listar todas las ventas
- `POST /api/ventas` - Crear nueva venta
- `GET /api/ventas/{id}` - Obtener venta por ID

### Compras
- `GET /api/compras` - Listar todas las compras
- `POST /api/compras` - Crear nueva compra
- `PUT /api/compras/{id}/pagar` - Registrar pago de compra

### Caja
- `POST /api/caja/apertura` - Apertura de caja
- `POST /api/caja/cierre` - Cierre de caja
- `GET /api/caja/sesiones` - Listar sesiones de caja

### Informes
- `GET /api/informes/ventas` - Reporte de ventas en PDF
- `GET /api/informes/compras` - Reporte de compras en PDF
- `GET /api/inventario/stock` - Reporte de stock en PDF

## 🏗️ Estructura del Proyecto

```
Backend-Gestion-Inventario/
├── src/
│   ├── main/
│   │   ├── java/com/gestioninventariodemo2/cruddemo2/
│   │   │   ├── Controller/          # Controladores REST
│   │   │   ├── DTO/                 # Data Transfer Objects
│   │   │   ├── Exception/           # Manejo de excepciones
│   │   │   ├── Model/               # Entidades JPA
│   │   │   ├── Repository/          # Repositorios Spring Data
│   │   │   ├── Security/            # Configuración de seguridad
│   │   │   └── Services/            # Lógica de negocio
│   │   └── resources/
│   │       └── application.properties
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## 🔒 Seguridad

El sistema implementa seguridad mediante:
- **JWT Tokens** para autenticación stateless
- **Spring Security** para autorización
- **Roles y permisos** para control de acceso
- **Validación de datos** en todos los endpoints

## 🧪 Testing

```bash
./mvnw test
```

## 📝 Variables de Entorno

Las siguientes variables de entorno pueden ser configuradas:

- `SPRING_DATASOURCE_URL` - URL de conexión a la base de datos
- `SPRING_DATASOURCE_USERNAME` - Usuario de la base de datos
- `SPRING_DATASOURCE_PASSWORD` - Contraseña de la base de datos
- `JWT_SECRET` - Clave secreta para JWT
- `JWT_EXPIRATION` - Tiempo de expiración del token (ms)
- `SERVER_PORT` - Puerto del servidor

## 🤝 Contribución

Las contribuciones son bienvenidas. Por favor:
1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.

## 👨‍💻 Autor

**Octavio Ramírez**
- GitHub: [@OctavioRamirez10](https://github.com/OctavioRamirez10)

## 🙏 Agradecimientos

- Spring Boot Team por el excelente framework
- Comunidad de desarrolladores por el soporte

---

⭐ Si te gusta este proyecto, ¡dale una estrella en GitHub!
