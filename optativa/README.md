# API REST CRUD - Producto

## Descripción
API REST completa para gestionar productos usando Spring Boot 4.0.3, Java 17, Maven y Base de Datos H2 en memoria.

## Características Implementadas

### Entidad Producto
- **id**: Identificador único (generado automáticamente)
- **nombre**: Nombre del producto (requerido, máximo 100 caracteres)
- **descripcion**: Descripción del producto (máximo 500 caracteres)
- **precio**: Precio del producto (requerido)
- **cantidad**: Cantidad disponible (requerida)
- **fechaCreacion**: Fecha de creación (automática)
- **fechaActualizacion**: Fecha de última actualización (automática)

### Endpoints REST

#### 1. Obtener todos los productos
```
GET /api/productos
```

#### 2. Obtener un producto por ID
```
GET /api/productos/{id}
```

#### 3. Buscar productos por nombre
```
GET /api/productos/buscar?nombre=nombre_del_producto
```

#### 4. Crear un nuevo producto
```
POST /api/productos
Content-Type: application/json

{
  "nombre": "Laptop",
  "descripcion": "Laptop de alta gama",
  "precio": 1500.00,
  "cantidad": 10
}
```

#### 5. Actualizar un producto
```
PUT /api/productos/{id}
Content-Type: application/json

{
  "nombre": "Laptop actualizada",
  "descripcion": "Laptop de última generación",
  "precio": 1600.00,
  "cantidad": 12
}
```

#### 6. Eliminar un producto
```
DELETE /api/productos/{id}
```

## Estructura del Proyecto

```
src/
├── main/
│   ├── java/com/example/optativa/
│   │   ├── entity/
│   │   │   └── Producto.java              (Entidad JPA)
│   │   ├── repository/
│   │   │   └── ProductoRepository.java    (Interfaz de acceso a datos)
│   │   ├── service/
│   │   │   └── ProductoService.java       (Lógica de negocio)
│   │   ├── controller/
│   │   │   └── ProductoController.java    (Endpoints REST)
│   │   ├── dto/
│   │   │   └── ErrorResponse.java         (DTO para respuestas de error)
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java (Manejador de excepciones)
│   │   └── OptativaApplication.java       (Clase principal)
│   └── resources/
│       └── application.properties         (Configuración)
```

## Dependencias Agregadas

- **spring-boot-starter-web**: Para crear la API REST
- **spring-boot-starter-data-jpa**: Para acceso a datos con JPA
- **h2**: Base de datos en memoria

## Configuración H2

La base de datos H2 está configurada en memoria con las siguientes credenciales:
- **URL**: jdbc:h2:mem:testdb
- **Usuario**: sa
- **Contraseña**: (vacía)
- **Consola H2**: http://localhost:8080/h2-console

## Ejecución del Proyecto

### Requisitos
- Java 17
- Maven 3.6+

### Compilación
```bash
mvn clean compile
```

### Ejecución
```bash
mvn spring-boot:run
```

O si utilizas el wrapper de Maven:
```bash
./mvnw spring-boot:run
```

### Construcción JAR
```bash
mvn clean package
java -jar target/optativa-0.0.1-SNAPSHOT.jar
```

## Acceso a la API

Una vez que el servidor esté en ejecución:
- **API REST**: http://localhost:8080/api/productos
- **Consola H2**: http://localhost:8080/h2-console

## Ejemplo de Uso con cURL

### Crear un producto
```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Mouse",
    "descripcion": "Mouse inalámbrico",
    "precio": 25.00,
    "cantidad": 50
  }'
```

### Obtener todos los productos
```bash
curl http://localhost:8080/api/productos
```

### Obtener un producto
```bash
curl http://localhost:8080/api/productos/1
```

### Buscar por nombre
```bash
curl http://localhost:8080/api/productos/buscar?nombre=Mouse
```

### Actualizar un producto
```bash
curl -X PUT http://localhost:8080/api/productos/1 \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Mouse Pro",
    "descripcion": "Mouse inalámbrico profesional",
    "precio": 35.00,
    "cantidad": 45
  }'
```

### Eliminar un producto
```bash
curl -X DELETE http://localhost:8080/api/productos/1
```

## Características de Seguridad

- ✅ CORS habilitado para todas las rutas
- ✅ Manejo global de excepciones
- ✅ Validación automática de campos
- ✅ Timestamps automáticos en creación y actualización
- ✅ Consultas preparadas mediante JPA

## Tecnologías Utilizadas

- **Spring Boot**: 4.0.3
- **Java**: 17
- **Maven**: 3.6+
- **H2 Database**: Base de datos en memoria
- **JPA/Hibernate**: ORM
- **Lombok**: Reducción de boilerplate code

---

**Proyecto creado:** Marzo 2026
**Versión:** 0.0.1-SNAPSHOT

