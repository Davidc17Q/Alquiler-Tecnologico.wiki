## Implementación del Patrón Creacional en TechRent

### 1. Problema identificado (antes de la refactorización)

La funcionalidad crítica seleccionada es **“Crear Alquiler con cálculo de tarifa dinámica”**.

En una arquitectura Django tradicional, esta lógica suele concentrarse en la vista:

- **Lógica de negocio en la view**:
  - Cálculo de tarifas (`precio * días`, temporadas, demanda, stock).
  - Validaciones de dominio (fechas, disponibilidad de equipo, usuario).
  - Cambios de estado y persistencia (`.save()` directo).
- **Acoplamiento fuerte a Django**:
  - El dominio depende de `HttpRequest`, `JsonResponse`, ORM y detalles de infraestructura.
- **Dificultad para probar**:
  - No hay puntos claros para inyectar mocks ni cambiar comportamiento por entorno.

El taller exige aplicar:

- **Service Layer** (vista < 15 líneas).
- **Patrón Builder** (construcción y validación del `Alquiler`).
- **Patrón Factory** (cambio de comportamiento con `ENV_TYPE`).
- **Arquitectura en capas** (`domain/`, `application/`, `infrastructure/`, `views`).

### 2. Solución arquitectónica aplicada

- **Capa de Interfaz**:
  - Archivo: `rentals/views.py`
  - `CrearAlquilerView` es una CBV muy delgada:
    - Lee datos del `request`.
    - Instancia el `AlquilerService`.
    - Devuelve `JsonResponse`.
  - No contiene lógica de negocio ni llamadas directas a `.save()`.

- **Capa de Aplicación (Service Layer)**:
  - Archivo: `application/services/alquiler_service.py`
  - `AlquilerService`:
    - Orquesta todo el flujo de creación de alquiler:
      - Usar `AlquilerBuilder` para construir un `Alquiler` válido.
      - Invocar `TarifaFactory` → `MotorTarifasReal` / `MotorTarifasMock`.
      - Calcular el costo final.
      - Actualizar stock del `Equipo`.
      - Guardar el `Alquiler`.
      - Enviar la notificación (`NotificadorMock` / `NotificadorEmail`).
    - Usa `@transaction.atomic` para garantizar consistencia.

- **Capa de Dominio**:
  - Builder:
    - Archivo: `domain/builders/alquiler_builder.py`
    - `AlquilerBuilder` implementa Fluent Interface:
      - `.para_usuario(usuario)`
      - `.con_equipo(equipo)`
      - `.en_fechas(fecha_inicio, fecha_fin)`
      - `.build()`
    - Valida:
      - Usuario obligatorio.
      - Equipo obligatorio y con stock disponible.
      - Fechas obligatorias, no en el pasado, `fin > inicio`.
    - En caso de error, `build()` lanza `ValidationError`.
  - Motor de tarifas:
    - Archivo: `rentals/domain/motor_tarifas.py`
    - `MotorTarifasReal` aplica:
      - Temporada alta (+25 %).
      - Alta demanda (>80 %) (+15 %).
      - Baja disponibilidad (stock < 3) (+10 %).
    - `MotorTarifasMock` devuelve solo `precio_por_dia * días`.
    - Internamente usa un mini Strategy para temporada, demanda y disponibilidad.

- **Capa de Infraestructura**:
  - Motor de tarifas:
    - Archivo: `rentals/infra/tarifa_factory.py`
    - `TarifaFactory` decide el motor de tarifas según `ENV_TYPE` (`DEV`/`PROD`).
  - Notificaciones:
    - Directorio: `infrastructure/notificadores/`
      - `base.py`: `NotificadorBase` (interfaz).
      - `mock.py`: `NotificadorMock` (imprime en consola).
      - `email.py`: `NotificadorEmail` (usa `send_mail`, pensado para SendGrid/SES).
    - `infrastructure/factories/notificador_factory.py`:
      - `NotificadorFactory.crear()` decide el notificador según `ENV_TYPE` (`development` / `production`).


### 3. Métricas de mejora

- **Vista de creación de alquiler**:
  - Antes: vista con mezcla de responsabilidades (controlador + servicio + dominio).
  - Ahora: `CrearAlquilerView` tiene 6 líneas efectivas y solo:
    - Lee `request.POST` y `request.user`.
    - Llama a `AlquilerService`.
    - Devuelve `JsonResponse`.

- **Separación de capas**:
  - Dominio no sabe de HTTP.
  - Service no importa `django.http`.
  - Vistas no contienen lógica de negocio.

- **Testabilidad**:
  - Se puede probar:
    - `AlquilerBuilder` de forma aislada.
    - `AlquilerService` con `NotificadorMock`.
    - `MotorTarifasReal`/`Mock` vía `TarifaFactory` y `ENV_TYPE`.



### 4. Diagrama de clases

<img width="1558" height="838" alt="image" src="https://github.com/user-attachments/assets/d6fb3555-ae09-404e-b7ee-87cea42ad743" />




