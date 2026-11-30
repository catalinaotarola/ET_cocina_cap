<div align="center">

# 🍽️ Cocina Capital

### Plataforma móvil de descubrimiento e intermediación gastronómica

**Caso:** COCINA CAPITAL · Región de Valparaíso
**Asignatura:** DSY1105 · Desarrollo de Aplicaciones Móviles · Duoc UC

[📲 Descargar APK firmado](entrega/CocinaCapital-v1.0.apk)

</div>

---

## 👥 Integrantes

| Integrante | Rol principal en el proyecto |
|---|---|
| Catalina Otárola | App Android (pantallas, ViewModels, Retrofit), pruebas unitarias, firma del APK |
| Catalina Reyes | Microservicios Spring Boot, base de datos, pruebas de endpoints, tablero Trello |

Tablero Trello: `PEGAR AQUÍ EL LINK DEL TABLERO`

---

## 💻 Código fuente

Este repositorio es la **entrega del Examen Transversal**: presentación, APK firmado y llave. El código completo está en:

- **App Android y microservicios:** https://github.com/catalinaotarola/CocinaCapital
  - App: [`app/`](https://github.com/catalinaotarola/CocinaCapital/tree/main/app)
  - Microservicios: [`microservicios/`](https://github.com/catalinaotarola/CocinaCapital/tree/main/microservicios)
- **Caso del cliente:** [`docs/Caso_DSY1105_Cocina_Capital.pdf`](docs/Caso_DSY1105_Cocina_Capital.pdf)

---

## 📌 El caso

**COCINA CAPITAL** es una PYME de la Región de Valparaíso que conecta a personas que buscan experiencias culinarias con restaurantes y locales del rubro.

**Problema:**

- Los **consumidores** buscan dónde comer de forma lineal y estática en buscadores web, sin variedad de alternativas ni incentivos claros.
- Los **locales gastronómicos** ofrecen productos de calidad, pero no tienen visibilidad suficiente para atraer clientes de forma continua.
- En los **periodos de baja demanda** los locales igual deben pagar sus costos fijos, sin certeza de ingresos.

**Lo que pide el cliente:** un prototipo funcional (MVP) en Android que permita descubrir alternativas culinarias mediante **promociones dirigidas según el perfil y la ubicación** de cada usuario, aumentando la visibilidad de los locales y rentabilizando sus horarios de baja demanda.

**Perfiles de usuario:**

| Perfil | Necesidad |
|---|---|
| **Consumidor** (principal) | Explorar ofertas, ver el detalle de los restaurantes, recibir avisos de promociones según su perfil y obtener beneficios para canjear en los locales |
| **Oferente / local** (secundario) | Publicar su catálogo y promociones dirigidas a sus horarios o temporadas de baja demanda |

---

## 💡 La solución

**Cocina Capital** es una app Android que recomienda promociones personalizadas y las convierte en beneficios canjeables:

| Problema | Cómo lo resuelve la app |
|---|---|
| Búsquedas sin variedad ni incentivos | **Recomendador** que ordena las promociones según gustos, presupuesto, cercanía, búsquedas recientes y fechas especiales del usuario |
| Poca visibilidad de los locales | Promociones en **Inicio**, en el mapa **"Cerca de ti"** y en **locales destacados** calculados por un microservicio según la calidad de sus reseñas |
| Baja demanda | Cada promoción tiene **días y horario**. El local publica en sus horas flojas y el recomendador da más puntos a las promociones de **baja demanda** |
| Beneficios efectivos | **Ticket de prepago → cupón con código QR** que el local valida desde su propio panel |
| Avisos según el perfil | **Notificaciones** antes de las fechas especiales del usuario (15, 8 y 1 día antes con 50 %, 35 % y 20 % de descuento), con una frecuencia que se adapta a cuánto usa la app |
| Confianza entre usuarios | **Reseñas** de la comunidad con CRUD completo |

### Funcionalidades


- **Cuenta y privacidad:** registro, inicio de sesión, sesión recordada con DataStore y eliminación de cuenta.
- **Perfil y preferencias:** categorías favoritas, presupuesto, restricciones y radio de cercanía.
- **Promociones:** listado con filtros y buscador. Cada promoción tiene días de la semana, horario, cupos, ticket de prepago y ocasión.
- **Cupones:** reserva por tiempo limitado, código QR y botón para copiar el código (portapapeles).
- **Fechas especiales:** avisos 15, 8 y 1 día antes de la fecha, con 50 %, 35 % y 20 % de descuento. La frecuencia de los avisos se adapta al uso de la app.
- **Correo nativo:** se abre la app de correo con un resumen cada vez que se guarda una fecha especial o una promoción.
- **Mapa "Cerca de ti":** GPS y osmdroid con los locales cercanos.
- **Panel del local:** crear y editar promociones y validar cupones escaneando el QR.
- **Notificaciones** con WorkManager.
- **Clima actual (API externa Open-Meteo):** sugerencia según el clima en la pantalla de Inicio, sin tocar los datos locales.
- **Reseñas (microservicio propio):** CRUD completo desde la app. Se pueden crear, ver, editar y eliminar las reseñas propias.
- **Locales destacados (microservicio propio):** recomendación por calidad de las reseñas, cercanía y gustos del usuario.
- **Catálogo sincronizado:** la app descarga locales y promociones desde el microservicio de catálogo y los guarda en Room.

- **Privacidad (Ley N.º 19.628 y N.º 21.719):** aceptación de la política de privacidad al registrarse, permisos explicados antes de pedirlos y datos de prueba ficticios.

---

## 📱 Capturas de pantalla

| Inicio de sesión | Inicio | Detalle y reseñas |
|:---:|:---:|:---:|
| ![Login](docs/capturas/login.png) | ![Inicio](docs/capturas/inicio.png) | ![Detalle](docs/capturas/detalle.png) |
| **Cupón con QR** | **Cerca de ti** | **Perfil** |
| ![Cupón](docs/capturas/cupon.png) | ![Cerca](docs/capturas/cerca.png) | ![Perfil](docs/capturas/perfil.png) |
| **Panel del local** | **Registro** | **Mis cupones** |
| ![Panel](docs/capturas/panel.png) | ![Registro](docs/capturas/registro.png) | ![Cupones](docs/capturas/cupones.png) |

---

## 🧭 Flujo de navegación

Las pantallas en verde son las pestañas de la barra inferior.

```mermaid
flowchart TD
    LOGIN["Login"] -->|"Crear una cuenta"| REGISTRO["Registro"]
    LOGIN -->|"¿Olvidaste tu clave?"| RECUPERAR["Recuperar clave"]
    LOGIN -->|"¿Tienes un local?"| PANEL["Panel del local"]
    LOGIN -->|"Ingresar"| INICIO
    REGISTRO -->|"Ver política"| POLITICA["Política de privacidad"]
    REGISTRO -->|"Cuenta creada"| PREF["Preferencias"]
    PREF -->|"Guardar"| INICIO
    PANEL -->|"Nueva / editar"| FORM["Formulario de promoción"]

    INICIO["Inicio · pestaña"] -.->|"barra inferior"| CERCA["Cerca de ti · pestaña"]
    INICIO -.->|"barra inferior"| CUPONES["Mis cupones · pestaña"]
    INICIO -.->|"barra inferior"| PERFIL["Perfil · pestaña"]

    INICIO -->|"Tocar promoción o destacado"| DETALLE["Detalle del local<br/>promoción + reseñas"]
    CERCA -->|"Tocar local"| DETALLE
    DETALLE -->|"Comprar ticket"| CUPON["Cupón con QR"]
    CUPONES -->|"Tocar cupón"| CUPON
    PERFIL -->|"Editar preferencias"| PREF
    PERFIL -->|"Agregar fecha"| FECHA["Nueva fecha especial"]
    PERFIL -->|"Cerrar sesión"| SALIR["Vuelve a Login"]

    classDef tab fill:#d9f2e6,stroke:#2e7d5b
    class INICIO,CERCA,CUPONES,PERFIL tab
```

---

## 🏗️ Arquitectura

La app sigue el patrón **MVVM**: las pantallas solo dibujan, los ViewModels guardan el estado (`StateFlow` + `UiState`) y los repositorios deciden si los datos vienen de Room o de internet.

```mermaid
flowchart LR
    subgraph APP["App Android · Kotlin + Jetpack Compose"]
        UI["Pantallas<br/>Compose + Material 3"] --> VM["ViewModels<br/>StateFlow + UiState"]
        VM --> REPO["Repositorios"]
        REPO --> ROOM[("Room<br/>7 tablas")]
        REPO --> DS[("DataStore<br/>sesión")]
        REPO --> RF["Retrofit + OkHttp + Gson"]
    end
    RF -->|"HTTP :8081"| MSC["ms-catalogo<br/>Spring Boot"]
    RF -->|"HTTP :8082"| MSR["ms-resenas<br/>Spring Boot"]
    RF -->|"HTTPS"| OM["Open-Meteo<br/>API externa de clima"]
    MSR -->|"RestClient"| MSC
    MSC --> DBC[("H2 / MySQL<br/>catálogo")]
    MSR --> DBR[("H2 / MySQL<br/>reseñas")]
```

| Capa | Tecnología |
|---|---|
| Interfaz | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Estado | ViewModel, StateFlow, corrutinas |
| Datos locales | Room (SQLite, 7 tablas) y DataStore |
| Red | Retrofit, OkHttp, Gson |
| Backend | 2 microservicios Spring Boot 3.5 (Java 17, JPA, H2 / MySQL) |
| API externa | Open-Meteo (clima actual, sin clave) |
| Nativo | GPS (Fused Location), cámara (escáner QR), notificaciones (WorkManager), portapapeles, correo |
| Pruebas | JUnit, MockK, coroutines-test (app) · JUnit 5, Mockito (microservicios) |

---

## 🗃️ Modelo de datos local (Room)

```mermaid
erDiagram
    USUARIOS ||--o{ CUPONES : compra
    USUARIOS ||--o{ FECHAS_ESPECIALES : registra
    USUARIOS ||--o{ FAVORITOS : marca
    USUARIOS ||--o{ ACTIVIDAD : genera
    LOCALES ||--o{ PROMOCIONES : ofrece
    LOCALES ||--o{ FAVORITOS : "es favorito"
    PROMOCIONES ||--o{ CUPONES : genera
    USUARIOS {
        string correo PK
        string nombre
        string clave
        long fechaConsentimiento
        string preferencias
    }
    LOCALES {
        int id PK
        string nombre
        string categoria
        double latitud
        double longitud
    }
    PROMOCIONES {
        int id PK
        int localId FK
        string titulo
        string dias
        int horaInicio
        int horaFin
        int cuposDisponibles
        int precioTicket
        boolean bajaDemanda
    }
    CUPONES {
        long id PK
        string correoUsuario FK
        int promocionId FK
        string codigo
        string estado
        long venceReserva
    }
    FECHAS_ESPECIALES {
        long id PK
        string correoUsuario FK
        string nombre
        int dia
        int mes
    }
    FAVORITOS {
        string correoUsuario PK
        int localId PK
    }
    ACTIVIDAD {
        long id PK
        string correoUsuario FK
        string tipo
        string valor
        long fecha
    }
```

Las **reseñas** no se guardan en el teléfono: viven en `ms-resenas` porque las comparte toda la comunidad.

---

## 🔄 Flujo de un beneficio: del ticket al canje

```mermaid
flowchart LR
    A["Usuaria toca<br/>Comprar ticket"] --> B{"¿Promoción existe,<br/>vigente, con cupos<br/>y no comprada?"}
    B -->|"No"| X["Mensaje de error"]
    B -->|"Sí"| C["Genera código<br/>CC-XXXX-00<br/>reserva 48 h"]
    C --> D["Mis cupones<br/>QR + copiar código"]
    D --> E["Local escanea QR<br/>en su panel"]
    E --> F{"7 reglas:<br/>existe, es del local,<br/>no usado, vigente,<br/>día y horario"}
    F -->|"No"| Y["Mensaje con<br/>la regla que falló"]
    F -->|"Sí"| G["Cupón USADO<br/>beneficio entregado"]
```

---

## 📝 Ejemplo de integración: crear una reseña

```mermaid
sequenceDiagram
    actor U as Usuaria
    participant P as DetalleScreen
    participant VM as ResenasViewModel
    participant R as ResenasRepository
    participant MR as ms-resenas
    participant MC as ms-catalogo
    U->>P: Escribe estrellas y comentario
    P->>VM: guardar(...)
    VM->>VM: validarResena()
    VM->>R: publicar(...)
    R->>MR: POST /api/resenas (X-Usuario)
    MR->>MC: GET /api/locales (¿existe el local?)
    MC-->>MR: lista de locales
    MR->>MR: valida y guarda en H2
    MR-->>R: 201 Created + reseña
    R-->>VM: Resena
    VM->>R: resenasDe(localId)
    R->>MR: GET /api/locales/{id}/resenas
    MR-->>R: 200 OK + lista
    VM-->>P: UiState.Exito(lista)
    P-->>U: Muestra la reseña marcada como suya
```

---

## Endpoints

### Microservicio ms-catalogo (`http://localhost:8081`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/salud` | Estado del servicio |
| GET | `/api/catalogo` | Locales y promociones juntos (lo usa la app) |
| GET | `/api/locales` | Lista los locales |
| GET | `/api/locales/{id}` | Un local |
| POST | `/api/locales` | Crea un local (201) |
| PUT | `/api/locales/{id}` | Edita un local |
| DELETE | `/api/locales/{id}` | Elimina un local y sus promociones (204) |
| GET | `/api/promociones?localId=` | Lista las promociones (filtro opcional por local) |
| GET | `/api/promociones/{id}` | Una promoción |
| POST | `/api/promociones` | Crea una promoción (201) |
| PUT | `/api/promociones/{id}` | Edita una promoción |
| DELETE | `/api/promociones/{id}` | Elimina una promoción (204) |

### Microservicio ms-resenas (`http://localhost:8082`)

Las rutas de reseñas reciben el encabezado `X-Usuario` con el correo del usuario.

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/salud` | Estado del servicio |
| GET | `/api/locales/{localId}/resenas` | Reseñas de un local (marca `esMia`) |
| POST | `/api/resenas` | Crea una reseña (201). 409 si ya existe una del mismo usuario para ese local |
| PUT | `/api/resenas/{id}` | Edita la reseña propia (403 si es de otra persona) |
| DELETE | `/api/resenas/{id}` | Elimina la reseña propia (204) |
| GET | `/api/recomendaciones?lat=&lon=&radioKm=3&categorias=Pizza,Sushi&limite=5` | Locales destacados |

Los errores llegan como JSON: `{"error": "mensaje"}`.

### API externa: Open-Meteo

| Método | Ruta | Descripción |
|---|---|---|
| GET | `https://api.open-meteo.com/v1/forecast?latitude=&longitude=&current=temperature_2m,weather_code&timezone=auto` | Temperatura y código del clima actual |

## Pasos para ejecutar

### Requisitos

- Android Studio con un emulador de Android 8.0 o superior.
- Java 17 o superior. Sirve el que trae Android Studio, en `C:\Program Files\Android\Android Studio\jbr`.

### 1. Microservicios

Primero clona el repositorio con el código: `git clone https://github.com/catalinaotarola/CocinaCapital`

En una terminal `cmd`:

```bat
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
cd microservicios\ms-catalogo
mvnw.cmd spring-boot:run
```

En otra terminal `cmd`:

```bat
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
cd microservicios\ms-resenas
mvnw.cmd spring-boot:run
```

- Las bases de datos H2 se crean solas en `microservicios/<servicio>/datos/` y se llenan con datos de ejemplo la primera vez.
- Para revisar las tablas, entra a `http://localhost:8081/h2-console` y a `http://localhost:8082/h2-console`. Los datos son JDBC URL `jdbc:h2:file:./datos/catalogo` o `jdbc:h2:file:./datos/resenas`, usuario `sa` y clave vacía.
- Para usar MySQL en vez de H2, agrega `-Dspring-boot.run.profiles=mysql` al comando de arranque.

### 2. App

1. Abre la carpeta del proyecto en Android Studio y espera a que termine **Gradle Sync**.
2. Con los dos microservicios encendidos, ejecuta la app en el emulador. El emulador llega al computador por `10.0.2.2`.
3. Usuario de prueba: `sofia@correo.cl` / `cocina123`.

### 3. Pruebas

- **App:** clic derecho en `app/src/test/java` y luego **Run 'Tests in 'java'' with Coverage**.
- **Microservicios:** ejecuta `mvnw.cmd test` dentro de cada carpeta.

## 🔐 APK firmado

- APK: [`entrega/CocinaCapital-v1.0.apk`](entrega/CocinaCapital-v1.0.apk), compilado como *release*.
- Llave: [`keystore/cocinacapital.jks`](keystore/cocinacapital.jks), formato PKCS12, alias `cocinacapital`.
- La configuración de la firma está en [`keystore.properties`](keystore.properties) y en el bloque `signingConfigs` de [`app/build.gradle.kts`](https://github.com/catalinaotarola/CocinaCapital/blob/main/app/build.gradle.kts).
- Para generarlo: **Build ▸ Generate Signed App Bundle or APK ▸ APK**, o ejecutar `gradlew assembleRelease`.

| APK firmado | Archivo .jks |
|:---:|:---:|
| ![APK firmado](docs/capturas/apk-firmado.png) | ![Archivo .jks](docs/capturas/jks.png) |

> La llave y sus claves están en el repositorio porque la evaluación lo pide. En un proyecto real nunca se suben.

---

## 🎬 Video (opcional)

`PEGAR AQUÍ EL LINK DEL VIDEO (máximo 120 segundos)`
