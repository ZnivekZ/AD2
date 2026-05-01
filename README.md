# 🏢 Sistema de Gestión de Turnos — Grupo 5

> **Análisis y Diseño de Sistemas II** — Facultad de Ingeniería, UNMdP  
---

## 📋 Descripción

Sistema distribuido de **gestión de turnos y cola de atención** desarrollado en **Java SE-17**. Simula el funcionamiento de un sistema de turnos real (como el de un banco o entidad pública), donde los clientes se registran con su DNI, son encolados según un criterio de prioridad configurable y son atendidos por empleados en boxes de atención.

El sistema implementa una arquitectura **cliente-servidor multihilo** con comunicación vía **sockets TCP**, interfaz gráfica **Java Swing** y mecanismos de **alta disponibilidad** mediante redundancia de servidores con monitoreo por heartbeat.

---

## ✨ Funcionalidades principales

- 🔐 **Registro de clientes** mediante teclado numérico (ingreso de DNI de 8 dígitos)
- 📊 **Cola de atención con prioridad configurable**: orden de llegada, afinidad (VIP/Premium/Platinum/Gold) o grupo etario
- 👨‍💼 **Panel de empleados** con acciones: Siguiente, Finalizar Turno, Rellamar y Ausente
- 📺 **Monitor/Pantalla** pública que muestra la cola y el box que atiende a cada cliente
- 📈 **Estadísticas en tiempo real**: clientes atendidos, tiempo promedio de atención, promedio por hora, tiempo desocupado
- 🔄 **Alta disponibilidad**: servidor primario y secundario con failover automático mediante heartbeat
- 💾 **Persistencia polimórfica**: soporte para archivos TXT, JSON y XML
- 📝 **Registro de interacciones** (log) con fecha, hora y tipo de evento (REGISTRO/ATENCIÓN)

---

## 🏗️ Arquitectura

El proyecto sigue el patrón **MVC (Modelo-Vista-Controlador)** y aplica múltiples patrones de diseño GoF.

### Estructura del proyecto

```
AD2/
├── README.md
└── analisis/                              # Proyecto principal
    ├── src/
    │   ├── main/                          # Puntos de entrada (Main classes)
    │   │   ├── MainServer.java
    │   │   ├── MainCliente.java
    │   │   ├── MainPersonal.java
    │   │   ├── MainPantalla.java
    │   │   └── MainDisponibilidad.java
    │   ├── modelo/                        # Entidades de datos
    │   │   ├── Cliente.java
    │   │   ├── Cola.java
    │   │   ├── Pedido.java
    │   │   ├── Interaccion.java
    │   │   ├── EstadisticaEmpleado.java
    │   │   └── Empleado.java
    │   ├── vista/                         # Interfaces gráficas (Swing)
    │   │   ├── Ivista.java
    │   │   ├── VentanaServer.java
    │   │   ├── VentanaRegistro.java
    │   │   ├── VentanaPersonal.java
    │   │   ├── VentanaMonitor.java
    │   │   ├── VentanaEstadisticas.java
    │   │   └── VentanaDisponibilidad.java
    │   ├── controlador/                   # Controladores MVC
    │   │   ├── ControladorServer.java
    │   │   ├── ControladorCliente.java
    │   │   ├── ControladorPersonal.java
    │   │   └── ControladorMonitor.java
    │   └── negocio/                       # Lógica de negocio
    │       ├── Servidor.java
    │       ├── SistemaClientes.java
    │       ├── SistemaEmpleados.java
    │       ├── SistemaMonitor.java
    │       ├── MonitorDisponibilidad.java
    │       ├── EstadisticaServidor.java
    │       ├── Verificador.java
    │       ├── Strategies/                # Patrón Strategy
    │       │   ├── IEstrategia.java
    │       │   ├── EstrategiaDefault.java
    │       │   ├── EstrategiaAfinidad.java
    │       │   └── EstrategiaEdad.java
    │       ├── Factories/                 # Patrón Factory
    │       │   ├── ClienteFactory.java
    │       │   ├── TXTClienteFactory.java
    │       │   ├── JSONClienteFactory.java
    │       │   └── XMLClienteFactory.java
    │       └── State/                     # Patrón State
    │           ├── StateServer.java
    │           ├── StatePrincipalActivo.java
    │           └── StateSecundarioActivo.java
    ├── Javadoc/
    │   └── doc/                           # Documentación Javadoc generada
    ├── TP/                                # Documentación de TPs (PDFs)
    │   ├── TP N°2.pdf
    │   ├── TP N°3.pdf
    │   └── TP N°4.pdf
    ├── Diagramas.pdf                      # Diagramas del sistema
    ├── Manual de uso.txt                  # Manual de uso del sistema
    ├── config.txt                         # Configuración de prioridad y formato
    ├── db.json / db.txt / db.xml          # Base de datos de clientes
    ├── log.json / log.txt / log.xml       # Logs de interacciones
    └── interacciones.xml                  # Registro de interacciones (XML)
```

---

## 🧩 Patrones de diseño implementados

### 1. Strategy — Criterio de prioridad de atención

Permite cambiar dinámicamente el algoritmo de encolamiento sin modificar la lógica del servidor.

| Estrategia | Clase | Comportamiento |
|---|---|---|
| **Default** | `EstrategiaDefault` | Orden de llegada (FIFO) |
| **Afinidad** | `EstrategiaAfinidad` | VIP → Premium → Platinum → Gold |
| **Edad** | `EstrategiaEdad` | 60+ → 45-60 → 30-45 → 18-30 |

```
IEstrategia (interfaz)
├── EstrategiaDefault
├── EstrategiaAfinidad
└── EstrategiaEdad
```

### 2. Factory Method — Persistencia de datos

Abstrae la creación de clientes y el registro de interacciones según el formato de archivo configurado.

| Factory | Clase | Formato |
|---|---|---|
| **TXT** | `TXTClienteFactory` | Archivos de texto plano delimitados por `\|` |
| **JSON** | `JSONClienteFactory` | Archivos JSON |
| **XML** | `XMLClienteFactory` | Archivos XML |

```
ClienteFactory (abstracta)
├── TXTClienteFactory
├── JSONClienteFactory
└── XMLClienteFactory
```

### 3. State — Estado del servidor activo

Gestiona el comportamiento del sistema de empleados según cuál servidor está activo, facilitando el cambio transparente entre servidor primario y secundario.

```
StateServer (interfaz)
├── StatePrincipalActivo   → Escucha del servidor primario (puerto 1)
└── StateSecundarioActivo  → Escucha del servidor secundario (puerto 2)
```

### 4. Observer — Notificación de cambios

- `Servidor` extiende `Observable`: notifica a la vista del servidor sobre nuevas conexiones y estadísticas.
- `SistemaEmpleados` extiende `Observable`: notifica al controlador de personal sobre actualizaciones en la cola.
- `SistemaMonitor` extiende `Observable`: notifica a la pantalla/monitor sobre cambios en la cola y atenciones.

### 5. Singleton

- `SistemaClientes.getInstancia()` — Una única instancia del sistema de clientes.
- `SistemaEmpleados.getInstancia()` — Una única instancia del sistema de empleados.
- `SistemaMonitor.getInstancia()` — Una única instancia del sistema monitor.

### 6. MVC (Modelo-Vista-Controlador)

Separación completa entre la lógica de negocio, la presentación y el control de eventos:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| **Modelo** | `modelo` | Entidades de datos (`Cliente`, `Cola`, `Pedido`, etc.) |
| **Vista** | `vista` | Interfaces gráficas Swing (ventanas) |
| **Controlador** | `controlador` | Manejo de eventos e interacción entre modelo y vista |

---

## 🔄 Alta disponibilidad (Heartbeat + Failover)

El sistema implementa redundancia activa con dos servidores:

```
┌──────────────┐       Heartbeat (cada 2s)       ┌───────────────────────┐
│   Servidor   │ ──────────────────────────────── │     Monitor de        │
│   Primario   │                                  │   Disponibilidad      │
│  (Puerto 1)  │                                  │    (Puerto 777)       │
└──────────────┘                                  └───────────────────────┘
                                                           │
                        Si no hay heartbeat en 5s          │ Activa
                        ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ▼
                                                  ┌──────────────┐
                                                  │   Servidor   │
                                                  │  Secundario  │
                                                  │  (Puerto 2)  │
                                                  └──────────────┘
```

**Flujo de failover:**
1. El servidor primario envía un heartbeat (`"PUM PUM"`) cada **2 segundos** al Monitor de Disponibilidad.
2. Si el monitor no recibe heartbeat en **5 segundos**, detecta la caída.
3. Envía señal de activación (código `17`) al servidor secundario.
4. Todos los clientes, empleados y monitores conmutan automáticamente al servidor secundario.
5. Cuando el servidor primario se reinicia, envía señal (código `777`) y **resincroniza la cola** con los datos que recopiló el secundario.

---

## ⚙️ Configuración

El archivo `config.txt` controla dos parámetros (una línea por cada uno):

### Línea 1 — Criterio de prioridad
| Valor | Criterio |
|---|---|
| `0` | Orden de llegada (default) |
| `1` | Por afinidad (VIP > Premium > Platinum > Gold) |
| `2` | Por grupo etario (60+ > 45-60 > 30-45 > 18-30) |

### Línea 2 — Formato de archivo
| Valor | Formato |
|---|---|
| `0` | TXT (default) |
| `1` | JSON |
| `2` | XML |

**Ejemplo** (`config.txt`):
```
1
1
```
> Esto configura prioridad por afinidad y persistencia en formato JSON.

---

## 🗄️ Base de datos de clientes

Los clientes pre-registrados se almacenan en el archivo correspondiente según la configuración:

**`db.txt`** (formato TXT):
```
43989453|Gold|24
12312312|Premium|62
45645645|VIP|75
```

**`db.json`** (formato JSON):
```json
[
  { "DNI": "43989453", "afinidad": "Gold", "edad": 24 },
  { "DNI": "12312312", "afinidad": "Premium", "edad": 62 }
]
```

**`db.xml`** (formato XML):
```xml
<Clientes>
    <Cliente>
        <DNI>43989453</DNI>
        <Afinidad>Gold</Afinidad>
        <Edad>24</Edad>
    </Cliente>
</Clientes>
```

---

## 🚀 Ejecución

### Requisitos previos

- **Java SE 17** o superior
- IDE recomendado: **Eclipse** (proyecto Buildship/Gradle)

### Orden de ejecución

> ⚠️ **Es importante respetar este orden para el correcto funcionamiento.**

| Paso | Componente | Clase Main | Descripción |
|---|---|---|---|
| 1️⃣ | **Servidor** | `MainServer` | Iniciar y dar clic en "Iniciar Server" |
| 2️⃣ | **Personal** | `MainPersonal` | Un empleado por cada box de atención |
| 3️⃣ | **Monitor** | `MainPantalla` | Pantalla pública que muestra la cola |
| 4️⃣ | **Cliente** | `MainCliente` | Terminal de registro de clientes por DNI |

### Alta disponibilidad (opcional)

| Paso | Componente | Clase Main | Descripción |
|---|---|---|---|
| 1️⃣ | **Servidor Primario** | `MainServer` | Se detecta automáticamente como primario |
| 2️⃣ | **Servidor Secundario** | `MainServer` | Se detecta como secundario (puerto 2) |
| 3️⃣ | **Monitor Disponibilidad** | `MainDisponibilidad` | Monitorea heartbeats y gestiona failover |
| 4️⃣ | Personal, Monitor, Cliente | (igual que arriba) | Se conectan a ambos servidores |

> Para simular una caída, cerrar el servidor primario. El monitor de disponibilidad activará automáticamente el secundario. Al reabrir el primario, se resincroniza el estado.
>
> **Máximo de servidores simultáneos: 2.**

---

## 🖥️ Interfaces del sistema

| Ventana | Descripción |
|---|---|
| **VentanaServer** | Panel de control del servidor: iniciar, ver conexiones activas y acceder a estadísticas |
| **VentanaRegistro** | Teclado numérico para que el cliente ingrese su DNI de 8 dígitos |
| **VentanaPersonal** | Panel del empleado: muestra box asignado, cola de espera y botones de acción |
| **VentanaMonitor** | Pantalla pública: muestra la cola y los clientes siendo atendidos con su box |
| **VentanaEstadisticas** | Dashboard con métricas: clientes atendidos, tiempos, promedios por hora |
| **VentanaDisponibilidad** | Monitoreo de heartbeats y log de eventos de failover |

---

## 📈 Estadísticas

El servidor recopila las siguientes métricas en tiempo real:

- **Clientes atendidos** — Total acumulado
- **Segundos atendiendo** — Tiempo total ocupado con clientes
- **Segundos desocupado** — Tiempo total sin atender
- **Segundos totales** — Tiempo operativo total
- **Promedio de atención** — Segundos promedio por cliente
- **Promedio por hora** — Clientes atendidos por hora

---

## 📄 Documentación

- 📚 **Javadoc**: Disponible en `analisis/Javadoc/doc/index.html`
- 📐 **Diagramas**: `analisis/Diagramas.pdf`
- 📝 **Manual de uso**: `analisis/Manual de uso.txt`
- 📎 **Trabajos Prácticos**: `analisis/TP/TP N°2.pdf`, `TP N°3.pdf`, `TP N°4.pdf`

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Java SE 17** | Lenguaje de programación |
| **Java Swing** | Interfaz gráfica de usuario |
| **Java Sockets (TCP)** | Comunicación cliente-servidor |
| **Java Threads** | Concurrencia y multithreading |
| **Java I/O** | Persistencia en archivos (TXT, JSON, XML) |
| **Observable/Observer** | Patrón Observer nativo de Java |
| **Eclipse + Gradle** | IDE y sistema de build |

---

Proyecto desarrollado para la cátedra de **Análisis y Diseño de Sistemas II**  
**Facultad de Ingeniería** — Universidad Nacional de Mar del Plata (FI UNMdP)

---