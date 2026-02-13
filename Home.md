## Implementación del Patrón Creacional en TechRent

### 1. Problema identificado (antes de la refactorización)

La funcionalidad crítica seleccionada es **“Crear Alquiler con cálculo de tarifa dinámica”**.  
En una arquitectura tradicional/ingenua de Django, el flujo suele tener estos problemas:

- **Lógica de negocio en la vista**:
  - Cálculo de tarifas (`precio * días`, temporadas, demanda, stock).
  - Validaciones de dominio (fechas, disponibilidad de equipo, usuario).
  - Cambios de estado y persistencia (`.save()` directo en la view).
- **Acoplamiento fuerte a Django**:
  - El dominio depende de `HttpRequest`, `JsonResponse`, ORM y detalles de infraestructura.
- **Dificultad para probar**:
  - No hay puntos claros para inyectar mocks.
  - Es complejo cambiar el comportamiento (por ejemplo, entre DEV/PROD).

El taller exige:

- **Service Layer**: la vista debe tener **< 15 líneas** y delegar toda la lógica.
- **Patrón Builder**: para construir y validar el `Alquiler`.
- **Patrón Factory**: para cambiar comportamiento según `ENV_TYPE`.
- **Arquitectura en capas**: `domain/`, `application/`, `infrastructure/`, `views`.

En lugar de dejar todo en `views.py`, se diseñó una arquitectura clara por capas con patrones creacionales.

---

### 2. Solución arquitectónica

#### 2.1. Capas definidas

- **Capa de Interfaz (Presentación)**  
  - `rentals/views.py`  
  - Contiene la `Class Based View` (`CrearAlquilerView`) que:
    - Lee datos del `request`.
    - Instancia el servicio de aplicación.
    - Retorna `JsonResponse`.  
  - **No contiene lógica de negocio.**

- **Capa de Aplicación (Service Layer)**  
  - `application/services/alquiler_service.py`  
  - Clase `AlquilerService`:
    - Orquesta el flujo completo:
      - Valida y construye el alquiler con `AlquilerBuilder`.
      - Usa `TarifaFactory` → `MotorTarifasReal/Mock` para calcular costo.
      - Actualiza stock de `Equipo`.
      - Persiste el `Alquiler`.
      - Envía notificación usando un `Notificador` creado por `NotificadorFactory`.
    - Usa `@transaction.atomic`.

- **Capa de Dominio (`domain/`)**  
  - `domain/builders/alquiler_builder.py`: `AlquilerBuilder` (Builder).
  - `rentals/domain/motor_tarifas.py`: `MotorTarifasReal` + `MotorTarifasMock` + estrategias.
  - Encapsulan:
    - Reglas de fechas.
    - Disponibilidad de equipo.
    - Cálculo de tarifa dinámica (temporada, demanda, disponibilidad).

- **Capa de Infraestructura (`infrastructure/` y `rentals/infra/`)**  
  - `infrastructure/notificadores/base.py`: `NotificadorBase` (interfaz).
  - `infrastructure/notificadores/mock.py`: `NotificadorMock`.
  - `infrastructure/notificadores/email.py`: `NotificadorEmail`.
  - `infrastructure/factories/notificador_factory.py`: `NotificadorFactory` (Factory por `ENV_TYPE`).
  - `rentals/infra/tarifa_factory.py`: `TarifaFactory` (Factory para `MotorTarifas`).

---

### 3. Diagrama de clases (Mermaid)

classDiagram
    direction LR

    class CrearAlquilerView {
        +post(request)
    }

    class AlquilerService {
        +crear_por_defecto()
        +crear_alquiler(datos)
        -_obtener_equipo()
        -_parsear_fechas()
        -_es_demanda_alta()
        -_es_baja_disponibilidad()
        -_decrementar_stock()
    }

    class AlquilerBuilder {
        +para_usuario(usuario)
        +con_equipo(equipo)
        +en_fechas(inicio, fin)
        +build()
    }

    class TarifaFactory {
        +crear_motor()
    }

    class MotorTarifasReal {
        +calcular_tarifa(precio_por_dia, dias, contexto)
    }

    class MotorTarifasMock {
        +calcular_tarifa(precio_por_dia, dias, contexto)
    }

    class NotificadorFactory {
        +crear()
    }

    class NotificadorBase {
        <<interface>>
        +enviar_confirmacion(alquiler)
        +enviar_recordatorio(alquiler)
    }

    class NotificadorMock {
        +enviar_confirmacion(alquiler)
        +enviar_recordatorio(alquiler)
    }

    class NotificadorEmail {
        +enviar_confirmacion(alquiler)
        +enviar_recordatorio(alquiler)
    }

    class Equipo
    class Alquiler

    CrearAlquilerView --> AlquilerService : usa
    AlquilerService --> AlquilerBuilder : usa
    AlquilerService --> TarifaFactory : usa
    TarifaFactory --> MotorTarifasReal
    TarifaFactory --> MotorTarifasMock
    AlquilerService --> NotificadorFactory : usa
    NotificadorFactory --> NotificadorBase
    NotificadorBase <|-- NotificadorMock
    NotificadorBase <|-- NotificadorEmail
    AlquilerService --> Equipo
    AlquilerService --> Alquiler

