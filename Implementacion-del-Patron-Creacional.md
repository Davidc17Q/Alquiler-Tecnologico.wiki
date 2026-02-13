## TechRent

### 1. Alcance de la funcionalidad

- **Proyecto**: TechRent – plataforma de alquiler de equipos tecnológicos.
- **Funcionalidad refactorizada**: creación de un **Alquiler** con **cálculo de tarifa dinámica**.
- **Requisitos del taller**:
  - Service Layer (vista < 15 líneas, sin lógica de negocio).
  - Patrón **Builder** para construcción/validación del `Alquiler`.
  - Patrón **Factory** para variar comportamiento según entorno (`ENV_TYPE`).
  - Arquitectura en capas (`domain/`, `application/`, `infrastructure/`, `views`).

El objetivo es aislar las reglas de negocio (tarifas, validaciones) del framework Django, mejorando mantenibilidad, testabilidad y cumplimiento de SOLID.

---

### 2. Arquitectura por capas

#### 2.1. Estructura de directorios

```text
Alquiler-Tecnologico/
├── application/
│   └── services/
│       └── alquiler_service.py
├── domain/
│   └── builders/
│       └── alquiler_builder.py
├── infrastructure/
│   ├── factories/
│   │   └── notificador_factory.py
│   └── notificadores/
│       ├── base.py
│       ├── email.py
│       └── mock.py
└── rentals/
    ├── domain/
    │   ├── motor_tarifas.py
    │   └── alquiler_builder.py  (versión previa, ahora reemplazada por domain/builders/)
    ├── infra/
    │   └── tarifa_factory.py
    ├── models.py
    ├── urls.py
    └── views.py
```

#### 2.2. Responsabilidades por capa

- **Presentación (`rentals/views.py`)**
  - `CrearAlquilerView` (CBV):
    - Lee datos de `request.POST` y el `request.user`.
    - Crea una instancia de `AlquilerService` mediante `AlquilerService.crear_por_defecto()`.
    - Devuelve un `JsonResponse` con el resultado.
  - Sin validaciones de dominio ni acceso directo al ORM → cumple SRP.

- **Aplicación (`application/services/alquiler_service.py`)**
  - `AlquilerService` implementa el **caso de uso** “Crear Alquiler con cálculo de tarifa dinámica”:
    - Obtiene el `Equipo` y valida su existencia.
    - Parsea y valida fechas de entrada.
    - Usa `AlquilerBuilder` para construir un objeto `Alquiler` válido (no persistido).
    - Usa `TarifaFactory` → `MotorTarifasReal/Mock` para calcular la tarifa final.
    - Actualiza el stock del `Equipo` y guarda el `Alquiler` dentro de un `@transaction.atomic`.
    - Envía una notificación (mock o email) usando `NotificadorFactory`.

- **Dominio**
  - `domain/builders/alquiler_builder.py`:
    - `AlquilerBuilder`:
      - Fluent interface:
        - `para_usuario(usuario)`
        - `con_equipo(equipo)`
        - `en_fechas(fecha_inicio, fecha_fin)`
      - Valida:
        - Usuario obligatorio.
        - Equipo obligatorio y con `stock_disponible > 0`.
        - Fechas obligatorias, `fecha_inicio` no en el pasado y `fecha_fin > fecha_inicio`.
      - `build()` lanza `ValidationError` si encuentra errores, y solo entonces retorna una instancia de `Alquiler` no persistida.
  - `rentals/domain/motor_tarifas.py`:
    - `MotorTarifasReal`:
      - Calcula el precio base: `precio_por_dia * días`.
      - Aplica incrementos según:
        - Temporada alta (+25 %).
        - Alta demanda (>80 % de ocupación) (+15 %).
        - Baja disponibilidad (stock < 3) (+10 %).
    - `MotorTarifasMock`:
      - Devuelve simplemente `precio_por_dia * días`.
    - Estrategias internas (`EstrategiaTemporada`, `EstrategiaDemanda`, `EstrategiaDisponibilidad`) implementan un mini patrón **Strategy** para cada ajuste.

- **Infraestructura**
  - `rentals/infra/tarifa_factory.py`:
    - `TarifaFactory` selecciona el motor de tarifas según `ENV_TYPE`:
      - `"PROD"` → `MotorTarifasReal`.
      - `"DEV"` (u otros) → `MotorTarifasMock`.
  - `infrastructure/notificadores/`:
    - `NotificadorBase`: interface para envío de notificaciones de alquiler.
    - `NotificadorMock`: implementación de prueba (solo imprime en consola).
    - `NotificadorEmail`: implementación real basada en `send_mail` (pensada para integrar SendGrid/SES).
  - `infrastructure/factories/notificador_factory.py`:
    - `NotificadorFactory.crear()`:
      - Lee `ENV_TYPE`.
      - `"development" / "DEV"` → `NotificadorMock`.
      - `"production" / "PROD"` → `NotificadorEmail`.

---

### 4. Justificación de decisiones de diseño

#### 4.1. Service Layer

- Se centraliza la lógica de negocio del caso de uso en `AlquilerService`:
  - Cumple el principio **SRP**: la vista deja de coordinar múltiples responsabilidades.
  - Facilita pruebas unitarias: el servicio recibe datos simples (`dict`) y objetos de dominio, sin depender de `HttpRequest`.
  - Permite inyección de dependencias:
    - `notificador` (mock/email).
    - `modelo_alquiler` (para posibles dobles de prueba).
    - `tarifa_factory` (motor real/mock).

#### 4.2. Builder (`AlquilerBuilder`)

- Evita construir objetos `Alquiler` parcialmente válidos en distintas partes del código.
- Encapsula:
  - Todas las **reglas de creación** de un alquiler (usuario, equipo, fechas).
  - Verificaciones de disponibilidad de equipo.
- `build()` es el único punto que:
  - Asegura que los datos son consistentes.
  - Lanza `ValidationError` si existen errores → no se llega a `.save()` sin pasar las validaciones.
- Esto respeta **Tell, Don’t Ask** y reduce duplicación de lógica de validación.

#### 4.3. Factory (`TarifaFactory` y `NotificadorFactory`)

- Los requisitos del taller exigen demostrar cambio de comportamiento según entorno.
- `TarifaFactory`:
  - Cambia entre `MotorTarifasReal` y `MotorTarifasMock` sin modificar el código del Service.
  - Permite ejecutar pruebas con lógica simplificada (Mock) o con reglas completas (Real).
- `NotificadorFactory`:
  - Desacopla el caso de uso del mecanismo concreto de notificación.
  - Permite:
    - En **development** → `NotificadorMock` (no se envían correos reales).
    - En **production** → `NotificadorEmail` (envío real vía `send_mail` o futuros proveedores).
- Ambas factories mejoran **Open/Closed**: se pueden agregar nuevas implementaciones sin tocar el servicio.

#### 4.4. Motor de Tarifas (Strategy interno)

- `MotorTarifasReal` aplica reglas de:
  - Temporada, demanda y disponibilidad.
- Separamos cada regla en una estrategia (`EstrategiaTemporada`, `EstrategiaDemanda`, `EstrategiaDisponibilidad`):
  - Facilita probar cada ajuste de forma aislada.
  - Permite extender o modificar reglas sin cambiar la interface de `MotorTarifasReal`.
- `MotorTarifasMock` existe para soportar pruebas y entornos de desarrollo donde no interesa la complejidad de la tarifa.

#### 4.5. Vista delgada (< 15 líneas)

- La vista de creación de alquiler cumple:
  - **Máximo 15 líneas**.
  - Solo:
    - Recupera datos del request.
    - Invoca el Service.
    - Retorna una respuesta HTTP.
- Esto muestra claramente la separación entre:
  - Lógica de presentación.
  - Lógica de aplicación/dominio.


### 5. Diagrama de clases

<img width="1558" height="838" alt="image" src="https://github.com/user-attachments/assets/d6fb3555-ae09-404e-b7ee-87cea42ad743" />




