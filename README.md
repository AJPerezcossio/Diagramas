# MiniMarketWeb - Documentación Técnica Oficial

## 1. Descripción General

**MiniMarketWeb** es una **plataforma integral de gestión de minimarket** construida con tecnologías modernas de frontend y backend. Proporciona funcionalidades completas para la administración de un negocio de venta minorista, desde la gestión de inventario hasta la entrega de productos a domicilio.

La aplicación implementa un sistema **multirrol (RBAC)** que permite diferentes niveles de acceso y funcionalidades según el tipo de usuario:
- **Clientes**: Compra online, consulta catálogo, programa de lealtad
- **Empleados**: Gestión operativa, inventario, asistencia
- **Administradores**: Control total del sistema, configuración
- **Cajeros**: Procesamiento de pagos y ventas
- **Repartidores**: Gestión de entregas a domicilio

El sistema está diseñado para ser **escalable, mantenible y fácilmente extendible**.

---

## 2. Objetivos

### 2.1 Objetivos Funcionales
1. ✅ Proporcionar plataforma e-commerce completa para clientes
2. ✅ Gestionar inventario de productos en tiempo real
3. ✅ Procesar ventas y pagos de forma segura
4. ✅ Implementar programa de lealtad con puntos y recompensas
5. ✅ Gestionar promociones avanzadas (descuentos, 2x1, combos, cupones)
6. ✅ Coordinar entregas a domicilio con repartidores
7. ✅ Administrar políticas de devolución de productos
8. ✅ Calcular nómina y gestionar recursos humanos
9. ✅ Programar turnos de trabajo de empleados
10. ✅ Registrar asistencia de personal
11. ✅ Proporcionar análisis y reportes de negocio
12. ✅ Soportar múltiples métodos de pago

### 2.2 Objetivos No Funcionales
- **Rendimiento**: Carga rápida de páginas (<2s), respuestas API <500ms
- **Disponibilidad**: 99.5% uptime en ambiente de producción
- **Seguridad**: Autenticación robusta, validación de datos, protección de datos
- **Escalabilidad**: Soportar crecimiento de usuarios y datos
- **Usabilidad**: Interfaz intuitiva y responsive para todos los dispositivos
- **Mantenibilidad**: Código limpio, documentado y bien estructurado

---

## 3. Arquitectura

### 3.1 Patrón Arquitectónico: Clean Architecture + Feature-Based

El proyecto implementa **Clean Architecture** combinada con una estructura **feature-based**, garantizando separación de responsabilidades clara:

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTACIÓN (React)                     │
│  Pages, Components, UI, Routing, State Management           │
├─────────────────────────────────────────────────────────────┤
│                    LÓGICA DE NEGOCIOS                       │
│  Services, Hooks, Validaciones, Reglas de negocio           │
├─────────────────────────────────────────────────────────────┤
│                 ACCESO A DATOS (Supabase)                   │
│  PostgreSQL, Real-time Subscriptions, Migrations            │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Capas Identificadas

**3.2.1 Capa de Presentación (src/)**
- **pages/**: Componentes de páginas por rol (cliente, empleado, admin, cajero, repartidor)
- **components/**: Componentes reutilizables (ProtectedRoute, Layout, LoadingScreen)
- **store/**: State management con Zustand (Auth, Cart, Theme)
- **hooks/**: Custom hooks para lógica compartida (useInitializeData, useDataLoader, useLealtadPoints)

**3.2.2 Capa de Servicios (src/lib/)**
- **dataService.js**: Carga centralizada de datos (CRUD básico)
- **lealtadService.js**: Lógica del programa de lealtad
- **promocionesService.js**: Gestión de promociones avanzadas
- **devolucionesService.js**: Política de devoluciones y procesamiento
- **nominaService.js**: Cálculo de nómina y RH
- **turnosService.js**: Programación y gestión de turnos
- **supabase.js**: Configuración y cliente Supabase con mock local

**3.2.3 Capa de Acceso a Datos**
- **Supabase/PostgreSQL**: Base de datos en la nube
- **Mock Local**: Sistema simulado para desarrollo sin conexión
- **Real-time Subscriptions**: Actualizaciones en tiempo real

### 3.3 Diagrama de Flujo de Datos

```
Usuario → Componente React → Zustand Store → Service Layer → Supabase
  ↑                                                              ↓
  └──────────────────────────────────────────────────────────────┘
            (Estado reactivo, actualizaciones automáticas)
```

### 3.4 Flujo de Autenticación

```
1. Usuario ingresa credenciales
2. LoginPage llamada useAuthStore.signIn()
3. Verifica en tabla 'usuario' de Supabase
4. Normaliza rol y carga datos adicionales (empleado/cliente)
5. Guarda sesión en localStorage (persistencia)
6. Redirige según rol a dashboard correspondiente
7. ProtectedRoute valida permisos en rutas
```

---

## 4. Tecnologías Utilizadas

### 4.1 Frontend
| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| React | 18.2.0 | Librería de UI |
| Vite | 5.0.8 | Build tool y dev server |
| React Router | 6.21.0 | Enrutamiento y navegación |
| Tailwind CSS | 3.4.0 | Estilos y diseño responsive |
| Zustand | 4.4.7 | State management ligero |
| Lucide React | 0.303.0 | Iconografía |
| React Hot Toast | 2.4.1 | Notificaciones |

### 4.2 Backend
| Tecnología | Propósito |
|-----------|----------|
| Supabase | Backend as a Service (PostgreSQL) |
| PostgreSQL | Base de datos relacional |
| JWT | Autenticación y tokens |

### 4.3 Testing & QA
| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| Vitest | 4.1.6 | Testing framework (Vite-native) |
| React Testing Library | 16.3.2 | Testing de componentes React |
| jsdom | 29.1.1 | Simulación de DOM |
| @vitest/coverage-v8 | 4.1.6 | Code coverage reporting |

### 4.4 Utilidades
| Librería | Versión | Propósito |
|---------|---------|----------|
| date-fns | 3.0.6 | Manipulación de fechas |
| html5-qrcode | 2.3.8 | Lectura de códigos QR |
| qrcode.react | 4.2.0 | Generación de códigos QR |

### 4.5 Herramientas de Desarrollo
| Herramienta | Propósito |
|-----------|----------|
| ESLint | Linting de código |
| PostCSS | Procesamiento de CSS |
| Autoprefixer | Prefijos CSS automáticos |

---

## 5. Estructura del Proyecto

```
MiniMarketWeb/
│
├── MiniMarketWeb-final/              # Carpeta principal del proyecto
│   ├── src/                          # Código fuente principal
│   │   ├── App.jsx                   # Componente raíz con rutas
│   │   ├── main.jsx                  # Entry point
│   │   ├── index.css                 # Estilos globales
│   │   │
│   │   ├── components/               # Componentes reutilizables
│   │   │   ├── ProtectedRoute.jsx   # Envolvedor de rutas privadas
│   │   │   ├── Layout.jsx           # Layout compartido
│   │   │   ├── LoadingScreen.jsx    # Pantalla de carga
│   │   │   └── DataDiagnostics.jsx  # Diagnósticos de datos
│   │   │
│   │   ├── pages/                    # Páginas por rol (feature-based)
│   │   │   ├── LoginPage.jsx        # Autenticación
│   │   │   ├── RegisterPage.jsx     # Registro de clientes
│   │   │   ├── NotFound.jsx         # Página 404
│   │   │   │
│   │   │   ├── cliente/              # Dashboard de cliente
│   │   │   │   ├── Dashboard.jsx
│   │   │   │   ├── Catalogo.jsx     # Visualización de productos
│   │   │   │   ├── Carrito.jsx      # Carrito de compras
│   │   │   │   ├── Pedidos.jsx      # Historial de pedidos
│   │   │   │   ├── Devoluciones.jsx # Gestión de devoluciones
│   │   │   │   ├── Lealtad.jsx      # Visualización de puntos
│   │   │   │   ├── Perfil.jsx       # Datos del cliente
│   │   │   │   └── components/      # Sub-componentes
│   │   │   │
│   │   │   ├── empleado/             # Dashboard de empleado
│   │   │   │   ├── Dashboard.jsx    # Vista general
│   │   │   │   ├── AdminDashboard.jsx # Dashboard para admin
│   │   │   │   ├── Pedidos.jsx      # Gestión de pedidos
│   │   │   │   ├── Tareas.jsx       # Asignación de tareas
│   │   │   │   ├── Asistencia.jsx   # Registro personal
│   │   │   │   ├── AsistenciaEmpleados.jsx # Gestión de asistencia
│   │   │   │   ├── Inventario.jsx   # Gestión de stock
│   │   │   │   ├── Productos.jsx    # CRUD de productos
│   │   │   │   ├── Usuarios.jsx     # Gestión de usuarios
│   │   │   │   ├── HistorialRepartos.jsx # Rastreo
│   │   │   │   ├── Turnos.jsx       # Programación de turnos
│   │   │   │   ├── Devoluciones.jsx # Gestión de devoluciones
│   │   │   │   ├── AsignarTareas.jsx # Asignación de tareas
│   │   │   │   ├── Nomina.jsx       # Cálculo de nómina
│   │   │   │   ├── Promociones.jsx  # Gestión de promociones
│   │   │   │   ├── Lealtad.jsx      # Gestión de programa
│   │   │   │   └── tabs/            # Sub-componentes con pestañas
│   │   │   │
│   │   │   ├── cajero/               # Dashboard de cajero
│   │   │   │   └── Cajero.jsx       # Procesamiento de ventas
│   │   │   │
│   │   │   └── repartidor/           # Dashboard de repartidor
│   │   │       ├── Repartidor.jsx
│   │   │       └── Turnos.jsx       # Gestión de entregas
│   │   │
│   │   ├── store/                    # Zustand stores (state management)
│   │   │   ├── useAuthStore.js      # Estado de autenticación
│   │   │   ├── useCartStore.js      # Estado del carrito
│   │   │   └── useThemeStore.js     # Estado del tema (dark/light)
│   │   │
│   │   ├── hooks/                    # Custom React hooks
│   │   │   ├── useInitializeData.js # Inicialización de datos
│   │   │   ├── useDataLoader.js     # Carga de datos
│   │   │   └── useLealtadPoints.js  # Lógica de puntos
│   │   │
│   │   └── lib/                      # Servicios y utilidades
│   │       ├── supabase.js          # Cliente Supabase + Mock DB
│   │       ├── dataService.js       # CRUD centralizado
│   │       ├── lealtadService.js    # Programa de lealtad
│   │       ├── promocionesService.js # Gestión de promociones
│   │       ├── devolucionesService.js # Política de devoluciones
│   │       ├── nominaService.js     # Cálculo de nómina
│   │       ├── turnosService.js     # Gestión de turnos
│   │       └── currencyFormatter.js # Formatos de moneda
│   │
│   ├── test/                         # Suite de tests
│   │   ├── setup.js                 # Configuración de tests
│   │   ├── unit/                    # Tests unitarios
│   │   │   ├── currencyFormatter.test.js
│   │   │   ├── lealtadService.test.js
│   │   │   ├── promocionesService.test.js
│   │   │   ├── useAuthStore.test.js
│   │   │   └── useCartStore.test.js
│   │   ├── integration/             # Tests de integración
│   │   │   ├── authFlow.integration.test.jsx
│   │   │   ├── carritoLealtad.integration.test.js
│   │   │   ├── devolucionesService.integration.test.js
│   │   │   ├── lealtadService.integration.test.js
│   │   │   ├── promocionesCarrito.integration.test.js
│   │   │   └── ProtectedRoute.integration.test.jsx
│   │   └── e2e/                     # Tests end-to-end
│   │       ├── flujoCarrito.e2e.test.jsx
│   │       ├── flujoLogin.e2e.test.jsx
│   │       └── flujoRegistro.e2e.test.jsx
│   │
│   ├── database/                     # Definiciones de base de datos
│   │   ├── schema_extensiones.sql   # Tablas avanzadas (promociones, lealtad, nómina)
│   │   └── actualizar_precios_bs.sql # Scripts de migración
│   │
│   ├── public/                       # Assets estáticos
│   ├── index.html                    # HTML principal
│   ├── package.json                  # Dependencias del proyecto
│   ├── vite.config.js               # Configuración de Vite
│   ├── tailwind.config.js           # Configuración de Tailwind
│   ├── postcss.config.js            # Configuración de PostCSS
│   ├── vercel.json                  # Configuración de despliegue (Vercel)
│   └── .eslintrc.cjs                # Configuración de ESLint
│
├── infra/                            # Infraestructura (no-usado actualmente)
│   ├── setup.sh                     # Script de configuración
│   ├── Vagrantfile                  # Configuración VM
│   └── ansible/
│       └── playbook.yml             # Automatización
│
├── test-dashboard/                   # Dashboard de resultados de tests
│   ├── index.html
│   └── test-results.json
│
└── package.json                      # Dependencias raíz
```

---

## 6. Módulos del Sistema

### 6.1 Módulo de Autenticación y Autorización
**Ubicación**: `src/store/useAuthStore.js`, `src/components/ProtectedRoute.jsx`

**Responsabilidades**:
- Gestionar sesión de usuario (login, logout, registro)
- Persistir sesión en localStorage
- Validar roles y permisos
- Proteger rutas según rol del usuario

**Funcionalidades**:
- Autenticación básica (usuario/contraseña)
- Carga automática de perfil (empleado/cliente)
- Soporte para 5 roles: cliente, empleado, admin, cajero, repartidor
- Recuperación de sesión en reload

---

### 6.2 Módulo de Gestión de Productos e Inventario
**Ubicación**: `src/lib/dataService.js`, `src/pages/empleado/Productos.jsx`, `src/pages/empleado/Inventario.jsx`

**Responsabilidades**:
- CRUD de productos
- Gestión de stock y inventario
- Categorización de productos
- Búsqueda y filtrado

**Funcionalidades**:
- Crear, actualizar, eliminar productos
- Consultar productos por categoría
- Actualizar stock en tiempo real
- Historial de movimientos de inventario

---

### 6.3 Módulo de Carrito de Compras
**Ubicación**: `src/store/useCartStore.js`, `src/pages/cliente/Carrito.jsx`

**Responsabilidades**:
- Gestionar items del carrito
- Calcular totales y subtotales
- Aplicar descuentos y promociones
- Persistir carrito entre sesiones

**Funcionalidades**:
- Agregar/eliminar productos
- Actualizar cantidades
- Calcular total con impuestos
- Aplicar cupones y descuentos
- Guardar carrito en localStorage

---

### 6.4 Módulo de Ventas y Procesamiento de Pagos
**Ubicación**: `src/lib/dataService.js`, `src/pages/cajero/Cajero.jsx`, `src/pages/empleado/Pedidos.jsx`

**Responsabilidades**:
- Procesar ventas y órdenes
- Registrar métodos de pago
- Generar recibos/facturas
- Rastrear estado de pedidos

**Funcionalidades**:
- Crear venta con detalles de producto
- Múltiples métodos de pago (efectivo, tarjeta, crédito)
- Generación de puntos de lealtad
- Seguimiento de estado (pendiente, completada, cancelada)

---

### 6.5 Módulo de Programa de Lealtad
**Ubicación**: `src/lib/lealtadService.js`, `src/pages/cliente/Lealtad.jsx`, `src/pages/empleado/Lealtad.jsx`

**Responsabilidades**:
- Cálculo y acumulación de puntos
- Gestión de niveles de cliente
- Procesamiento de canjes
- Recompensas y beneficios

**Funcionalidades**:
- Puntos por compra (0.5 puntos por boliviano)
- Niveles de cliente (Bronze, Silver, Gold)
- Canjes de puntos por descuentos
- Historial de transacciones de puntos
- Configuración del programa

---

### 6.6 Módulo de Promociones Avanzadas
**Ubicación**: `src/lib/promocionesService.js`, `src/pages/empleado/Promociones.jsx`

**Responsabilidades**:
- Crear y gestionar promociones
- Aplicar descuentos automáticos
- Generar y validar cupones
- Combo y ofertas especiales

**Funcionalidades**:
- Descuentos por porcentaje o monto fijo
- Ofertas 2x1 y combos
- Cupones con código único
- Fecha de vigencia y límite de usos
- Aplicación automática en carrito

---

### 6.7 Módulo de Gestión de Entregas
**Ubicación**: `src/lib/dataService.js`, `src/pages/empleado/HistorialRepartos.jsx`, `src/pages/repartidor/Repartidor.jsx`

**Responsabilidades**:
- Asignar entregas a repartidores
- Rastrear estado de entregas
- Registrar confirmación de entrega
- Gestionar rutas de distribución

**Funcionalidades**:
- Crear reparto desde venta
- Asignación automática o manual
- Estados: pendiente, en ruta, entregado, devuelto
- Historial de entregas por repartidor
- Notificaciones de entrega

---

### 6.8 Módulo de Devoluciones
**Ubicación**: `src/lib/devolucionesService.js`, `src/pages/cliente/Devoluciones.jsx`, `src/pages/empleado/Devoluciones.jsx`

**Responsabilidades**:
- Gestionar políticas de devolución
- Procesar solicitudes de devolución
- Calcular reembolsos
- Historial de devoluciones

**Funcionalidades**:
- Período máximo de devolución (7 días)
- Estados: pendiente, aprobada, rechazada, procesada
- Motivos de devolución (defecto, cambio, etc.)
- Reembolso a cuenta o crédito
- Validación de condiciones del producto

---

### 6.9 Módulo de Gestión de Turnos
**Ubicación**: `src/lib/turnosService.js`, `src/pages/empleado/Turnos.jsx`, `src/pages/repartidor/Turnos.jsx`

**Responsabilidades**:
- Crear tipos de turnos
- Programar turnos de empleados
- Rotación automática
- Intercambio y cambios de turnos

**Funcionalidades**:
- Tipos de turnos (mañana, tarde, noche)
- Asignación de turnos por empleado
- Generación automática de calendario
- Solicitudes de cambio de turno
- Validación de disponibilidad

---

### 6.10 Módulo de Asistencia
**Ubicación**: `src/lib/dataService.js`, `src/pages/empleado/Asistencia.jsx`, `src/pages/empleado/AsistenciaEmpleados.jsx`

**Responsabilidades**:
- Registrar asistencia de empleados
- Calcular horas trabajadas
- Faltas y permisos
- Reportes de asistencia

**Funcionalidades**:
- Check-in y check-out
- Registro manual de asistencia
- Estados: presente, falta, permiso, licencia
- Cálculo de horas laborales
- Reportes por empleado/período

---

### 6.11 Módulo de Nómina y RH
**Ubicación**: `src/lib/nominaService.js`, `src/pages/empleado/Nomina.jsx`

**Responsabilidades**:
- Cálculo de salarios
- Deducciones y bonificaciones
- Generación de nómina
- Reportes de RH

**Funcionalidades**:
- Salario base por empleado
- Bonificaciones (transporte, antigüedad)
- Deducciones (AFP, impuestos)
- Cálculo de IVA
- Nómina por período
- Historial de pagos

---

### 6.12 Módulo de Gestión de Tareas
**Ubicación**: `src/pages/empleado/Tareas.jsx`, `src/pages/empleado/AsignarTareas.jsx`

**Responsabilidades**:
- Crear y asignar tareas
- Seguimiento de progreso
- Notificaciones de tareas
- Historial de tareas

**Funcionalidades**:
- Asignar tarea a empleado
- Estados de tarea (pendiente, en progreso, completada)
- Prioridades (baja, media, alta)
- Fechas de vencimiento
- Notificaciones

---

## 7. Funcionalidades Detectadas

### 7.1 Funcionalidades de Cliente
- ✅ Navegación de catálogo de productos
- ✅ Búsqueda y filtrado por categoría
- ✅ Agregar productos al carrito
- ✅ Visualizar promociones activas
- ✅ Aplicar cupones y descuentos
- ✅ Crear pedido y seleccionar método de pago
- ✅ Escoger tipo de entrega (tienda/domicilio)
- ✅ Rastrear pedido
- ✅ Ver historial de compras
- ✅ Consultar puntos de lealtad y nivel
- ✅ Canjear puntos por recompensas
- ✅ Solicitar devolución de productos
- ✅ Editar perfil y datos personales
- ✅ Ver estado de entregas

### 7.2 Funcionalidades de Empleado
- ✅ Dashboard con resumen de actividades
- ✅ Gestión de pedidos
- ✅ Actualización de inventario
- ✅ Registro de asistencia
- ✅ Ver turno asignado
- ✅ Crear y asignar tareas
- ✅ Visualizar tareas asignadas
- ✅ Rastreo de entregas
- ✅ Procesamiento de devoluciones
- ✅ Generación de reportes

### 7.3 Funcionalidades de Administrador
- ✅ Todas las funcionalidades de empleado
- ✅ Gestión de usuarios (CRUD)
- ✅ Gestión de productos (CRUD)
- ✅ Configuración de promociones avanzadas
- ✅ Configuración del programa de lealtad
- ✅ Configuración de política de devoluciones
- ✅ Cálculo y generación de nómina
- ✅ Programación de turnos
- ✅ Reportes y análisis
- ✅ Gestión de empleados
- ✅ Configuración de sistema

### 7.4 Funcionalidades de Cajero
- ✅ Procesamiento de ventas
- ✅ Aplicación de descuentos
- ✅ Procesamiento de pagos
- ✅ Generación de recibos
- ✅ Cierre de caja

### 7.5 Funcionalidades de Repartidor
- ✅ Ver entregas asignadas
- ✅ Confirmar entrega completada
- ✅ Rastreo de ruta
- ✅ Historial de entregas
- ✅ Reporte de entrega

---

## 8. Entidades del Dominio

### 8.1 Usuario
```
Atributos:
- id_usuario: Integer (PK)
- usuario: String (único, username para login)
- contrasena: String
- rol: Enum(cliente, empleado, admin, repartidor, cajero)
- activo: Boolean

Relaciones:
- 1:1 con Empleado (si rol es empleado/admin/repartidor)
- 1:1 con Cliente (si rol es cliente)
```

### 8.2 Cliente
```
Atributos:
- id_cliente: Integer (PK)
- id_usuario: Integer (FK)
- nombre: String
- tipo: String (Regular, VIP)
- ci_ruc: String
- direccion: String
- telefono: String
- credito: Decimal
- puntos: Integer (programa de lealtad)

Relaciones:
- 1:1 con Usuario
- 1:N con Venta
- 1:N con Devolución
- 1:N con PuntosCliente
```

### 8.3 Empleado
```
Atributos:
- id_empleado: Integer (PK)
- id_usuario: Integer (FK)
- nombre: String
- cargo: String (Cajero, Vendedor, Repartidor, Admin)
- telefono: String
- fecha_ingreso: Date
- salario_base: Decimal

Relaciones:
- 1:1 con Usuario
- 1:N con Venta (id_empleado)
- 1:N con Reparto
- 1:N con Asistencia
- 1:N con TurnoProgramacion
- 1:N con Tarea
```

### 8.4 Producto
```
Atributos:
- id_producto: Integer (PK)
- codigo: String (único, sku)
- nombre: String
- precio: Decimal
- stock: Integer
- categoria: String
- descripcion: String
- imagen_url: String

Relaciones:
- 1:N con DetalleVenta
- 1:N con Inventario
- 1:N con PromocionDetalle
```

### 8.5 Venta
```
Atributos:
- id_venta: Integer (PK)
- id_cliente: Integer (FK)
- id_empleado: Integer (FK)
- fecha: DateTime
- total: Decimal
- estado: Enum(pendiente, completada, cancelada)
- metodo_pago: String (efectivo, tarjeta, crédito)
- tipo_entrega: String (tienda, domicilio)
- puntos_ganados: Integer

Relaciones:
- N:1 con Cliente
- N:1 con Empleado
- 1:N con DetalleVenta
- 1:1 con Reparto (opcional, si entrega)
- 1:N con Devolución
```

### 8.6 DetalleVenta
```
Atributos:
- id_detalle_venta: Integer (PK)
- id_venta: Integer (FK)
- id_producto: Integer (FK)
- cantidad: Integer
- precio_unitario: Decimal
- subtotal: Decimal

Relaciones:
- N:1 con Venta
- N:1 con Producto
```

### 8.7 Reparto
```
Atributos:
- id_reparto: Integer (PK)
- id_venta: Integer (FK)
- id_empleado: Integer (FK repartidor)
- estado: String (Pendiente, EnRuta, Entregado, Devuelto)
- direccion_entrega: String
- fecha_asignacion: DateTime
- fecha_entrega: DateTime

Relaciones:
- 1:1 con Venta
- N:1 con Empleado (repartidor)
```

### 8.8 PromocionAvanzada
```
Atributos:
- id_promocion: Integer (PK)
- nombre: String
- tipo: Enum(descuento, 2x1, combo, cupon)
- descripcion: String
- condiciones: String
- fecha_inicio: Date
- fecha_fin: Date
- activa: Boolean
- descuento_porcentaje: Decimal
- monto_descuento: Decimal
- minimo_compra: Decimal

Relaciones:
- 1:N con PromocionDetalle
- 1:N con Cupon
```

### 8.9 ProgramaLealtad
```
Atributos:
- id_programa: Integer (PK)
- nombre: String
- puntos_por_dolar: Decimal (0.5 en este caso)
- puntos_minimos_canje: Integer (100)
- activo: Boolean

Relaciones:
- 1:N con NivelCliente
- 1:N con Recompensa
```

### 8.10 NivelCliente
```
Atributos:
- id_nivel: Integer (PK)
- nombre: String (Bronze, Silver, Gold, Platinum)
- puntos_minimos: Integer
- descuento_porcentaje: Decimal
- beneficios: String

Relaciones:
- N:1 con ProgramaLealtad
- 1:N con Cliente
```

### 8.11 PuntosCliente
```
Atributos:
- id_puntos: Integer (PK)
- id_cliente: Integer (FK)
- id_venta: Integer (FK)
- puntos_ganados: Integer
- fecha: DateTime

Relaciones:
- N:1 con Cliente
- N:1 con Venta
```

### 8.12 Devolucion
```
Atributos:
- id_devolucion: Integer (PK)
- id_venta: Integer (FK)
- id_cliente: Integer (FK)
- estado: String (Pendiente, Aprobada, Rechazada, Procesada)
- fecha: Date
- motivo: String

Relaciones:
- N:1 con Venta
- N:1 con Cliente
- 1:N con DevolucionDetalle
```

### 8.13 DevolucionDetalle
```
Atributos:
- id_devolucion_detalle: Integer (PK)
- id_devolucion: Integer (FK)
- id_producto: Integer (FK)
- cantidad_devuelta: Integer
- monto_reembolso: Decimal
- estado: String

Relaciones:
- N:1 con Devolucion
- N:1 con Producto
```

### 8.14 TurnoProgramacion
```
Atributos:
- id_turno: Integer (PK)
- id_empleado: Integer (FK)
- id_turno_tipo: Integer (FK)
- fecha: Date
- confirmado: Boolean

Relaciones:
- N:1 con Empleado
- N:1 con TurnoTipo
```

### 8.15 Asistencia
```
Atributos:
- id_asistencia: Integer (PK)
- id_empleado: Integer (FK)
- fecha: Date
- hora_entrada: Time
- hora_salida: Time
- estado: Enum(Presente, Falta, Permiso, Licencia)

Relaciones:
- N:1 con Empleado
```

### 8.16 NominaDetalle
```
Atributos:
- id_detalle: Integer (PK)
- id_periodo: Integer (FK)
- id_empleado: Integer (FK)
- sueldo_base: Decimal
- bonificaciones: Decimal
- deducciones: Decimal
- sueldo_neto: Decimal

Relaciones:
- N:1 con NominaPeriodo
- N:1 con Empleado
```

---

## 9. Base de Datos

### 9.1 Diagrama Relacional (Esquema Principal)

```
┌─────────────────────────────────────────────────────────────┐
│                       USUARIO CORE                         │
├─────────────────────────────────────────────────────────────┤
│ usuario (id_usuario, usuario, contraseña, rol, activo)     │
│    ├─ empleado (id_empleado, id_usuario, nombre, cargo)    │
│    └─ cliente (id_cliente, id_usuario, nombre, direccion)  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    INVENTARIO & VENTAS                      │
├─────────────────────────────────────────────────────────────┤
│ producto (id_producto, nombre, precio, stock, categoria)   │
│    ├─ inventario (id_inventario, id_producto, cantidad)    │
│    └─ detalle_venta (id_detalle, id_venta, id_producto)    │
│                                                              │
│ venta (id_venta, id_cliente, id_empleado, total, fecha)    │
│    ├─ detalle_venta (id_detalle, id_venta, id_producto)    │
│    ├─ reparto (id_reparto, id_venta, id_empleado)          │
│    └─ devolucion (id_devolucion, id_venta, estado)         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   PROGRAMA DE LEALTAD                       │
├─────────────────────────────────────────────────────────────┤
│ programa_lealtad (id_programa, nombre, puntos_por_dolar)   │
│    ├─ nivel_cliente (id_nivel, puntos_minimos)             │
│    ├─ puntos_cliente (id_puntos, id_cliente, puntos_ganan) │
│    ├─ recompensa (id_recompensa, puntos_requeridos)        │
│    └─ canje (id_canje, id_cliente, id_recompensa)          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                      PROMOCIONES                            │
├─────────────────────────────────────────────────────────────┤
│ promocion_avanzada (id_promocion, nombre, tipo, activa)    │
│    ├─ promocion_detalle (id_detalle, id_promocion, id_prod)│
│    └─ cupon (id_cupon, id_promocion, codigo, usado)        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     RECURSOS HUMANOS                        │
├─────────────────────────────────────────────────────────────┤
│ turno_tipo (id_turno_tipo, nombre, hora_inicio, hora_fin)  │
│ turno_programacion (id_turno, id_empleado, id_turno_tipo)  │
│ asistencia (id_asistencia, id_empleado, fecha, estado)     │
│ nomina_periodo (id_periodo, fecha_inicio, fecha_fin)       │
│ nomina_detalle (id_detalle, id_periodo, id_empleado, suel) │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Tablas Principales

| Tabla | Registros | Propósito |
|-------|-----------|----------|
| usuario | 4 (demo) | Autenticación de usuarios |
| cliente | 1 (demo) | Datos de clientes |
| empleado | 3 (demo) | Datos de empleados |
| producto | 5 (demo) | Catálogo de productos |
| venta | N | Registro de ventas |
| detalle_venta | N | Detalles de cada venta |
| reparto | N | Entregas a domicilio |
| promocion_avanzada | N | Promociones activas |
| programa_lealtad | 1 | Configuración de lealtad |
| nivel_cliente | 4 | Bronze, Silver, Gold, Platinum |
| asistencia | N | Registro de asistencia |
| nomina_configuracion | 1 | Configuración de nómina |

### 9.3 Relaciones Principales

```
usuario (1) ──────── (1:N) empleado
usuario (1) ──────── (1:N) cliente

empleado (1) ──────────── (1:N) venta
cliente (1) ──────────────── (1:N) venta

venta (1) ────── (1:N) detalle_venta ──── (N:1) producto
venta (1) ────── (1:1) reparto
venta (1) ────── (1:N) devolucion

cliente (1) ─────── (1:N) puntos_cliente
cliente (1) ─────── (1:N) devolucion

empleado (1) ────── (1:N) turno_programacion
empleado (1) ────── (1:N) asistencia
empleado (1) ────── (1:N) nomina_detalle

producto (1) ───── (1:N) promocion_detalle
producto (1) ───── (1:N) inventario
```

---

## 10. Flujo General del Sistema

### 10.1 Flujo de Inicio de Sesión
```
1. Usuario accede a http://localhost:3000/login
2. Ingresa usuario y contraseña
3. LoginPage llamada useAuthStore.signIn(usuario, password)
4. Service valida en tabla 'usuario' (Supabase/Mock)
5. Si es empleado/admin/repartidor:
   - Busca datos adicionales en tabla 'empleado'
6. Si es cliente:
   - Busca datos adicionales en tabla 'cliente'
7. Guarda sesión en localStorage (Zustand persist)
8. Redirige según rol:
   - cliente → /cliente
   - empleado/admin → /empleado
   - repartidor → /repartidor
   - cajero → /cajero
9. useInitializeData precarga datos según rol
```

### 10.2 Flujo de Compra (Cliente)
```
1. Cliente navega catálogo en /cliente/catalogo
2. dataService.loadProductos() carga desde BD
3. Cliente filtra por categoría (opcional)
4. Selecciona producto y agrega al carrito
5. useCartStore.addItem() agrega a Zustand store
6. Carrito persistido en localStorage
7. Cliente completa carrito en /cliente/carrito
8. Aplica promoción/cupón:
   - promocionesService.obtenerPromocionesActivas()
   - Valida condiciones (fecha, monto mínimo)
   - Calcula descuento
9. Selecciona método de pago y tipo entrega
10. Crea venta:
    - INSERT en tabla 'venta'
    - INSERT en tabla 'detalle_venta' (cada item)
    - Calcula puntos: lealtadService.calcularPuntosCompra()
    - INSERT en tabla 'puntos_cliente'
11. Si entrega domicilio:
    - Crea registro en tabla 'reparto'
    - Asigna a repartidor disponible
12. Redirige a confirmación
13. Cliente visualiza pedido en /cliente/pedidos
```

### 10.3 Flujo de Devolución
```
1. Cliente accede /cliente/devoluciones
2. devolucionesService.obtenerVentasElegiblesDevolucion()
   - Filtra ventas dentro de plazo (7 días)
   - Solo productos no devueltos
3. Cliente selecciona venta y producto
4. Ingresa cantidad y motivo
5. Crea solicitud:
   - INSERT en tabla 'devolucion'
   - INSERT en tabla 'devolucion_detalle'
   - Estado: 'Pendiente'
6. Admin/Empleado revisa en /empleado/devoluciones
7. Aprueba o rechaza según política
8. Si aprobada:
   - Procesa reembolso
   - Actualiza inventario
   - Cambia estado a 'Procesada'
   - Devuelve puntos si corresponde
```

### 10.4 Flujo de Nómina
```
1. Admin accede /empleado/nomina
2. nominaService.obtenerPeriodosNomina()
3. Selecciona período o crea uno nuevo
4. nominaService.calcularNominaPeriodo():
   - Obtiene empleados activos
   - Para cada empleado:
     a. Calcula horas trabajadas (tabla asistencia)
     b. Suma salario base
     c. Agrega bonificaciones (transporte, antigüedad)
     d. Resta deducciones (AFP, impuestos)
     e. Calcula IVA
     f. Genera sueldo neto
5. INSERT en tabla 'nomina_detalle'
6. Genera reporte en PDF
7. Registra en tabla 'pago_nomina'
```

### 10.5 Flujo de Turnos
```
1. Admin accede /empleado/turnos
2. turnosService.obtenerTiposTurnos()
3. Define período (ej: mes siguiente)
4. turnosService.generarTurnosPeriodo():
   - Para cada día del período:
     a. Para cada tipo de turno:
        - Asigna empleado rotativo
        - INSERT en tabla 'turno_programacion'
5. Admin puede ajustar manualmente
6. Empleados ven sus turnos en /empleado/turnos
7. Pueden solicitar cambios (tabla 'intercambio_turno')
```

---

## 11. Casos de Uso Identificados

### 11.1 Casos de Uso de Cliente

#### UC-01: Registrarse en el Sistema
**Actor**: Cliente potencial  
**Precondición**: Cuenta no existe  
**Flujo Normal**:
1. Accede a /register
2. Completa formulario (nombre, usuario, contraseña, teléfono, dirección, CI/RUC)
3. Sistema valida datos
4. Crea registro en tabla 'usuario' (rol='cliente')
5. Crea registro en tabla 'cliente'
6. Redirige a login

**Postcondición**: Usuario puede iniciar sesión

---

#### UC-02: Navegar Catálogo y Filtrar Productos
**Actor**: Cliente  
**Precondición**: Sesión iniciada  
**Flujo Normal**:
1. Accede a /cliente/catalogo
2. Visualiza productos con imagen, nombre, precio
3. Puede filtrar por categoría
4. Puede buscar por nombre
5. Visualiza stock disponible

**Postcondición**: Cliente ve productos disponibles

---

#### UC-03: Agregar Productos al Carrito
**Actor**: Cliente  
**Precondición**: Producto visualizado  
**Flujo Normal**:
1. Hace clic en "Agregar al carrito"
2. Ingresa cantidad
3. useCartStore.addItem() agrega a estado
4. Sistema persiste en localStorage
5. Muestra notificación de éxito

**Postcondición**: Producto en carrito, puede continuar comprando

---

#### UC-04: Aplicar Promoción o Cupón
**Actor**: Cliente  
**Precondición**: Carrito con items, promoción activa  
**Flujo Normal**:
1. En carrito, ingresa código de cupón
2. promocionesService valida:
   - Código existe y no usado
   - Fecha vigente
   - Monto mínimo cumplido
3. Si válido, aplica descuento
4. Recalcula total con descuento
5. Muestra ahorro

**Postcondición**: Descuento aplicado en carrito

---

#### UC-05: Crear Pedido (Finalizar Compra)
**Actor**: Cliente  
**Precondición**: Carrito con items  
**Flujo Normal**:
1. Accede a /cliente/carrito
2. Revisa resumen de compra
3. Selecciona método de pago (efectivo, tarjeta, crédito)
4. Selecciona tipo entrega (tienda, domicilio)
5. Si domicilio, confirma dirección
6. Hace clic "Finalizar Compra"
7. Sistema crea venta y detalles
8. Calcula y asigna puntos lealtad
9. Si entrega, asigna repartidor
10. Limpia carrito

**Postcondición**: Venta creada, pedido confirmado, se envía confirmación

---

#### UC-06: Consultar Puntos de Lealtad
**Actor**: Cliente  
**Precondición**: Sesión iniciada  
**Flujo Normal**:
1. Accede a /cliente/lealtad
2. Visualiza puntos actuales
3. Visualiza nivel (Bronze, Silver, Gold)
4. Ve próximo nivel y puntos faltantes
5. Visualiza recompensas disponibles
6. Puede canjear puntos

**Postcondición**: Cliente conoce su estado en programa

---

#### UC-07: Canjear Puntos por Recompensa
**Actor**: Cliente  
**Precondición**: Puntos suficientes, recompensa disponible  
**Flujo Normal**:
1. Selecciona recompensa en /cliente/lealtad
2. Confirma canje
3. Sistema valida puntos suficientes
4. INSERT en tabla 'canje'
5. Resta puntos de cliente
6. Genera comprobante
7. Actualiza estado de recompensa

**Postcondición**: Canje procesado, puntos restados, recompensa enviada

---

#### UC-08: Solicitar Devolución
**Actor**: Cliente  
**Precondición**: Venta dentro de 7 días, producto intacto  
**Flujo Normal**:
1. Accede a /cliente/devoluciones
2. Visualiza ventas elegibles (últimos 7 días)
3. Selecciona venta y producto
4. Ingresa cantidad y motivo
5. Sistema valida:
   - Fecha dentro de plazo
   - Producto no devuelto
   - Cantidad disponible
6. Crea solicitud (estado='Pendiente')
7. Muestra ID de devolución

**Postcondición**: Solicitud registrada, espera aprobación

---

#### UC-09: Rastrear Pedido
**Actor**: Cliente  
**Precondición**: Pedido creado  
**Flujo Normal**:
1. Accede a /cliente/pedidos
2. Visualiza lista de pedidos con estado
3. Selecciona pedido
4. Si tiene entrega:
   - Visualiza estado (Pendiente, EnRuta, Entregado)
   - Visualiza datos del repartidor
   - Visualiza fecha/hora estimada

**Postcondición**: Cliente conoce estado real del pedido

---

### 11.2 Casos de Uso de Empleado

#### UC-10: Registrar Asistencia
**Actor**: Empleado  
**Precondición**: Usuario tipo empleado  
**Flujo Normal**:
1. Accede a /empleado/asistencia
2. Hace clic en "Check-in" (entrada)
3. Sistema registra hora_entrada
4. Hace clic en "Check-out" (salida)
5. Sistema registra hora_salida
6. Calcula horas trabajadas
7. INSERT en tabla 'asistencia' (estado='Presente')

**Postcondición**: Asistencia registrada, horas calculadas

---

#### UC-11: Ver Turno Asignado
**Actor**: Empleado  
**Precondición**: Sesión iniciada  
**Flujo Normal**:
1. Accede a /empleado/turnos
2. Visualiza calendario del mes
3. Visualiza turnos asignados (coloreados)
4. Puede ver detalles (tipo, hora inicio/fin)
5. Opcionalmente puede solicitar cambio

**Postcondición**: Empleado conoce su programación

---

#### UC-12: Crear Venta (Cajero)
**Actor**: Cajero  
**Precondición**: Productos en inventario  
**Flujo Normal**:
1. Accede a /cajero o /empleado/pedidos
2. Crea nueva venta
3. Busca o escanea productos
4. Agrega cantidad de cada item
5. Sistema calcula subtotal
6. Aplica descuentos si aplican
7. Selecciona método de pago
8. Confirma venta
9. Sistema crea venta y detalles
10. Genera recibo
11. Si cliente conocido, asigna puntos

**Postcondición**: Venta registrada, recibo impreso

---

#### UC-13: Actualizar Inventario
**Actor**: Empleado  
**Precondición**: Stock a actualizar  
**Flujo Normal**:
1. Accede a /empleado/inventario
2. Visualiza lista de productos
3. Selecciona producto
4. Ingresa cantidad (entrada/salida)
5. Ingresa fecha y motivo
6. Confirma
7. Sistema actualiza stock
8. INSERT en tabla 'inventario'
9. Registra movimiento

**Postcondición**: Stock actualizado, movimiento registrado

---

#### UC-14: Asignar Repartidor
**Actor**: Admin/Empleado  
**Precondición**: Venta con entrega domicilio  
**Flujo Normal**:
1. Accede a /empleado/repartos o sistema crea automático
2. Visualiza repartos pendientes
3. Selecciona repartidor disponible
4. Confirma asignación
5. Sistema actualiza tabla 'reparto'
6. Notifica al repartidor

**Postcondición**: Reparto asignado, repartidor notificado

---

### 11.3 Casos de Uso de Administrador

#### UC-15: Crear/Editar Producto
**Actor**: Admin  
**Precondición**: Datos del producto listos  
**Flujo Normal**:
1. Accede a /empleado/productos
2. Hace clic "Crear Producto"
3. Completa formulario (código, nombre, precio, categoría, descripción, imagen)
4. Confirma
5. Sistema valida
6. INSERT o UPDATE en tabla 'producto'
7. Muestra confirmación

**Postcondición**: Producto creado/actualizado disponible

---

#### UC-16: Crear Promoción Avanzada
**Actor**: Admin  
**Precondición**: Productos disponibles  
**Flujo Normal**:
1. Accede a /empleado/promociones
2. Hace clic "Nueva Promoción"
3. Selecciona tipo (Descuento, 2x1, Combo, Cupón)
4. Ingresa datos:
   - Nombre y descripción
   - Condiciones
   - Fechas (inicio/fin)
   - Descuento (% o monto)
   - Monto mínimo
5. Selecciona productos aplicables
6. Confirma
7. Sistema INSERT en 'promocion_avanzada' y 'promocion_detalle'
8. Si tipo cupón, genera códigos

**Postcondición**: Promoción activa, aplicable en carrito

---

#### UC-17: Configurar Programa de Lealtad
**Actor**: Admin  
**Precondición**: Sistema iniciado  
**Flujo Normal**:
1. Accede a /empleado/lealtad
2. Visualiza configuración actual
3. Puede editar:
   - Puntos por bolíviano (ej: 0.5)
   - Puntos mínimos para canje (ej: 100)
   - Niveles de cliente
   - Recompensas disponibles
4. Confirma cambios
5. Sistema UPDATE en 'programa_lealtad'

**Postcondición**: Configuración actualizada, aplica a nuevas compras

---

#### UC-18: Generar Nómina
**Actor**: Admin  
**Precondición**: Período contable definido  
**Flujo Normal**:
1. Accede a /empleado/nomina
2. Selecciona período o crea nuevo
3. Hace clic "Generar Nómina"
4. Sistema para cada empleado:
   - Calcula horas trabajadas
   - Suma salario base
   - Agrega bonificaciones
   - Resta deducciones (AFP, etc.)
   - Calcula IVA
5. INSERT en 'nomina_detalle'
6. Genera reporte
7. Puede exportar

**Postcondición**: Nómina calculada, reporte disponible

---

#### UC-19: Programar Turnos
**Actor**: Admin  
**Precondición**: Tipos de turno creados, empleados activos  
**Flujo Normal**:
1. Accede a /empleado/turnos
2. Selecciona período (ej: mes siguiente)
3. Crea tipos de turnos si no existen (Mañana 8-16, Tarde 16-24, etc.)
4. Hace clic "Generar Automático"
5. Sistema asigna empleados rotativos
6. INSERT en 'turno_programacion'
7. Admin puede ajustar manualmente
8. Confirma programación

**Postcondición**: Turnos programados, empleados notificados

---

#### UC-20: Gestionar Usuarios
**Actor**: Admin  
**Precondición**: Rol admin  
**Flujo Normal**:
1. Accede a /empleado/usuarios
2. Visualiza lista de usuarios
3. Puede crear usuario:
   - Ingresa usuario, contraseña, rol, datos específicos
   - INSERT en 'usuario' y tabla relacionada
4. Puede editar usuario:
   - Cambia datos, rol, estado
   - UPDATE en base de datos
5. Puede eliminar usuario:
   - Marca como inactivo o elimina

**Postcondición**: Usuario creado/modificado/eliminado

---

## 12. Dependencias Internas

### 12.1 Dependencias entre Módulos

```
┌─────────────────┐
│  Auth Module    │ (useAuthStore)
└────────┬────────┘
         │
         ├──→ ProtectedRoute (valida acceso)
         ├──→ useInitializeData (precarga datos)
         └──→ Todos los módulos (requiere auth)

┌─────────────────┐
│ Product Module  │ (dataService)
└────────┬────────┘
         │
         ├──→ Catalog (visualización)
         ├──→ Cart (agregar items)
         ├──→ Inventory (actualización stock)
         └──→ Promotions (aplicar descuentos)

┌─────────────────┐
│  Cart Module    │ (useCartStore)
└────────┬────────┘
         │
         ├──→ Promotions (aplicar cupones)
         ├──→ Loyalty (calcular puntos)
         └──→ Sales (crear venta)

┌──────────────────┐
│ Promotions Module│ (promocionesService)
└────────┬─────────┘
         │
         ├──→ Cart (aplicar automático)
         ├──→ Admin (crear/editar)
         └──→ Sales (registrar descuento)

┌─────────────────┐
│ Loyalty Module  │ (lealtadService)
└────────┬────────┘
         │
         ├──→ Sales (asignar puntos)
         ├──→ Client (canje de puntos)
         └──→ Rewards (procesar recompensas)

┌──────────────────┐
│ Returns Module   │ (devolucionesService)
└────────┬─────────┘
         │
         ├──→ Admin (aprobación)
         ├──→ Sales (reembolso)
         └──→ Inventory (actualizar stock)

┌──────────────────┐
│ Delivery Module  │ (dataService)
└────────┬─────────┘
         │
         ├──→ Sales (crear reparto)
         ├──→ Delivery Person (asignar)
         └──→ Notifications (notificar)

┌─────────────────┐
│ Payroll Module  │ (nominaService)
└────────┬────────┘
         │
         ├──→ Attendance (horas trabajadas)
         ├──→ Admin (generar)
         └──→ Reports (generar reporte)

┌──────────────────┐
│ Shifts Module    │ (turnosService)
└────────┬─────────┘
         │
         ├──→ Admin (programación)
         ├──→ Employee (visualizar)
         └──→ Attendance (validar presencia)
```

### 12.2 Tablas Compartidas

```
LECTURA:
- usuario: leída por Auth, RH, Admin
- producto: leída por Catalog, Cart, Promotions, Inventory, Sales
- cliente: leída por Auth, Loyalty, Sales, Returns
- empleado: leída por Auth, RH, Payroll, Shifts

ESCRITURA:
- venta: escrita por Sales
- detalle_venta: escrita por Sales
- promocion_avanzada: escrita por Admin (Promotions)
- puntos_cliente: escrita por Loyalty, Sales
- asistencia: escrita por Employee (Attendance)
- turno_programacion: escrita por Admin (Shifts)
- nomina_detalle: escrita by Admin (Payroll)
```

---

## 13. Patrones de Diseño Detectados

### 13.1 Pattern: State Management Pattern (Zustand)
**Ubicación**: `src/store/`

```javascript
// Patrón: Centralized state with persistence
export const useAuthStore = create(
  persist(
    (set, get) => ({
      // state
      user: null,
      profile: null,
      
      // actions
      signIn: async (usuario, password) => {...},
      signUp: async (...) => {...},
      logout: () => set({ user: null, profile: null }),
    }),
    { name: 'auth-storage' } // persist to localStorage
  )
)
```

**Beneficios**:
- State ligero sin acciones asincrónicas complejas
- Persistencia automática en localStorage
- Reactividad con hooks de React
- Fácil de testear

---

### 13.2 Pattern: Service Layer Pattern
**Ubicación**: `src/lib/`

```javascript
// Patrón: Separación de lógica de negocio
class LealtadService {
  calcularPuntosCompra(totalCompra) { ... }
  registrarPuntosCompra(idCliente, idVenta, total) { ... }
  obtenerProgramaLealtad() { ... }
  // ... más métodos
}

export const lealtadService = new LealtadService()
```

**Beneficios**:
- Lógica separada de componentes
- Reutilizable en múltiples lugares
- Fácil de testear
- Patrón Single Responsibility

---

### 13.3 Pattern: Role-Based Access Control (RBAC)
**Ubicación**: `src/components/ProtectedRoute.jsx`

```javascript
// Patrón: Validación de rol en rutas
<ProtectedRoute requireEmpleado>
  <AdminDashboard />
</ProtectedRoute>

// ProtectedRoute valida:
if (requireEmpleado && profile.rol !== 'empleado' && profile.rol !== 'admin') {
  return <Navigate to="/login" />
}
```

**Beneficios**:
- Control de acceso a nivel de ruta
- Redirección automática si no autorizado
- Basado en roles definidos

---

### 13.4 Pattern: Custom Hooks Pattern
**Ubicación**: `src/hooks/`

```javascript
// Patrón: Lógica compartida encapsulada
export const useInitializeData = () => {
  const { profile } = useAuthStore()
  const initializeAppData = useCallback(async () => { ... }, [profile])
  
  useEffect(() => {
    initializeAppData()
  }, [initializeAppData])
  
  return { initializeAppData }
}
```

**Beneficios**:
- Reutilización de lógica en componentes
- Separación de concerns
- Fácil de testear

---

### 13.5 Pattern: Factory Pattern (Mock Database)
**Ubicación**: `src/lib/supabase.js`

```javascript
// Patrón: Abstracción de la fuente de datos
if (useMock) {
  // Usa base de datos local en memoria
  supabaseClient = new MockSupabaseClient(defaultDb)
} else {
  // Usa Supabase real
  supabaseClient = createClient(supabaseUrl, supabaseAnonKey)
}
```

**Beneficios**:
- Desarrollo sin conexión
- Testing sin BD real
- Fácil switch entre dev y prod

---

### 13.6 Pattern: Data Service Pattern (Repository-like)
**Ubicación**: `src/lib/dataService.js`

```javascript
// Patrón: Centralización de queries
export const loadProductos = async (filtros = {}) => { ... }
export const loadVentas = async (filtros = {}) => { ... }
export const loadClientes = async () => { ... }
```

**Beneficios**:
- Punto único de consulta
- Caché posible
- Validación centralizada
- Manejo de errores uniforme

---

## 14. Recomendaciones Técnicas

### 14.1 Mejoras Inmediatas (High Priority)

#### 1. Implementar Sistema de Notificaciones Real-time
**Descripción**: Actualmente las notificaciones se cargan manualmente. Implementar Supabase Real-time Subscriptions.

```javascript
// Mejora propuesta
useEffect(() => {
  const subscription = supabase
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'reparto'
    }, (payload) => {
      console.log('Nuevo reparto:', payload)
      // Actualizar estado
    })
    .subscribe()
  
  return () => subscription.unsubscribe()
}, [])
```

---

#### 2. Implementar Autenticación Segura con JWT
**Descripción**: Migrar de credenciales en BD a tokens JWT seguros.

```javascript
// Mejora propuesta
export const useAuthStore = create((set) => ({
  signIn: async (usuario, password) => {
    const { data, error } = await supabase.auth.signInWithPassword({
      email: usuario,
      password
    })
    // Usar token del JWT automáticamente
  }
}))
```

---

#### 3. Agregar Validación de Datos en Frontend
**Descripción**: Usar librería como `zod` para validar antes de enviar.

```javascript
import { z } from 'zod'

const ventaSchema = z.object({
  id_cliente: z.number().positive(),
  items: z.array(z.object({
    id_producto: z.number(),
    cantidad: z.number().min(1)
  })).min(1)
})

// Validar antes de crear venta
ventaSchema.parse(ventaData)
```

---

#### 4. Implementar Caché de Datos
**Descripción**: Cachear datos frecuentes para mejorar rendimiento.

```javascript
// Mejora propuesta con TanStack Query
import { useQuery } from '@tanstack/react-query'

export const useProductos = () => {
  return useQuery({
    queryKey: ['productos'],
    queryFn: () => dataService.loadProductos(),
    staleTime: 5 * 60 * 1000, // 5 minutos
    cacheTime: 10 * 60 * 1000 // 10 minutos
  })
}
```

---

#### 5. Agregar Error Boundaries
**Descripción**: Capturar errores en React para mejor UX.

```javascript
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    console.error('Error capturado:', error, errorInfo)
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />
    }

    return this.props.children
  }
}
```

---

### 14.2 Mejoras a Mediano Plazo (Medium Priority)

#### 6. Implementar API REST Backend
**Descripción**: Crear backend Node.js/Express para lógica compleja.

```
Backend API:
├── /auth (login, register, refresh token)
├── /productos (CRUD)
├── /ventas (crear venta con transacción)
├── /lealtad (calcular puntos, canjes)
├── /promociones (aplicar descuentos)
├── /nómina (generar nómina)
├── /reportes (análisis)
└── /webhooks (eventos)
```

---

#### 7. Implementar Testing Completo
**Descripción**: Aumentar cobertura de tests (actualmente ~30%).

```
Objetivo: 80%+ cobertura
├── Unit Tests: 50+ tests
├── Integration Tests: 30+ tests
├── E2E Tests: 10+ tests críticos
└── Performance Tests: Benchmarks

Herramientas:
- Vitest (ya presente)
- React Testing Library
- Playwright (E2E)
- msw (mock API)
```

---

#### 8. Implementar Analytics y Logging
**Descripción**: Rastrear eventos y errores para debugging.

```javascript
// Implementar Sentry para error tracking
import * as Sentry from "@sentry/react"

Sentry.init({
  dsn: process.env.VITE_SENTRY_DSN,
  environment: process.env.NODE_ENV
})

// Implementar Mixpanel para analytics
import mixpanel from 'mixpanel-browser'

mixpanel.track('Usuario compra producto', {
  id_producto: 1,
  precio: 100,
  fecha: new Date()
})
```

---

#### 9. Implementar Internacionalización (i18n)
**Descripción**: Soportar múltiples idiomas.

```javascript
// react-i18next
import i18n from 'i18next'

i18n.init({
  resources: {
    es: {
      translation: {
        "bienvenido": "Bienvenido {{nombre}}",
        "compra_exitosa": "¡Compra realizada con éxito!"
      }
    },
    en: { ... }
  }
})
```

---

### 14.3 Mejoras a Largo Plazo (Low Priority)

#### 10. Migrar a TypeScript
**Descripción**: Aumentar type safety y documentación automática.

```typescript
interface Usuario {
  id_usuario: number
  usuario: string
  rol: 'cliente' | 'empleado' | 'admin' | 'repartidor' | 'cajero'
  activo: boolean
}

interface Venta {
  id_venta: number
  id_cliente: number
  total: number
  estado: 'pendiente' | 'completada' | 'cancelada'
}
```

---

#### 11. Implementar Progressive Web App (PWA)
**Descripción**: Funcionamiento offline con service workers.

```javascript
// register-sw.js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
}

// Permite:
// - Usar offline
// - Install en home screen
// - Push notifications
```

---

#### 12. Implementar Testing de Performance
**Descripción**: Monitorear y optimizar rendimiento.

```javascript
// Web Vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals'

getCLS(console.log) // Cumulative Layout Shift
getFID(console.log) // First Input Delay
getLCP(console.log) // Largest Contentful Paint
```

---

#### 13. Implementar Disaster Recovery Plan
**Descripción**: Backup y recuperación de datos.

```
Plan:
1. Backup diario en AWS S3
2. Replicación en región alternativa
3. RTO (Recovery Time Objective): 1 hora
4. RPO (Recovery Point Objective): 1 hora
5. Testing mensual de recuperación
```

---

## 15. Dependencias Externas

### 15.1 Dependencias de Producción
```json
{
  "@supabase/supabase-js": "^2.39.0",
  "date-fns": "^3.0.6",
  "html5-qrcode": "^2.3.8",
  "lucide-react": "^0.303.0",
  "qrcode.react": "^4.2.0",
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-hot-toast": "^2.4.1",
  "react-router-dom": "^6.21.0",
  "zustand": "^4.4.7"
}
```

### 15.2 Dependencias de Desarrollo
```json
{
  "@testing-library/jest-dom": "^6.9.1",
  "@testing-library/react": "^16.3.2",
  "@vitejs/plugin-react": "^4.2.1",
  "vite": "^5.0.8",
  "vitest": "^4.1.6",
  "tailwindcss": "^3.4.0",
  "eslint": "^8.55.0"
}
```

---

## 16. Información UML Extraida

### 16.1 Actores

```
┌─────────────────────────────────────────────────────┐
│                     ACTORES                         │
├─────────────────────────────────────────────────────┤
│ 1. Cliente             - Compra, consulta catálogo │
│ 2. Empleado            - Gestión operativa         │
│ 3. Administrador       - Control total del sistema │
│ 4. Cajero              - Procesamiento de pagos    │
│ 5. Repartidor          - Gestión de entregas      │
│ 6. Sistema             - Actualizaciones automáticas│
└─────────────────────────────────────────────────────┘
```

---

### 16.2 Casos de Uso (Principales)

```
UC-001: Registrarse
UC-002: Iniciar Sesión
UC-003: Navegar Catálogo
UC-004: Agregar al Carrito
UC-005: Aplicar Promoción
UC-006: Crear Pedido
UC-007: Consultar Puntos
UC-008: Canjear Puntos
UC-009: Solicitar Devolución
UC-010: Rastrear Pedido
UC-011: Registrar Asistencia
UC-012: Ver Turno
UC-013: Crear Venta (Cajero)
UC-014: Actualizar Inventario
UC-015: Crear Promoción (Admin)
UC-016: Generar Nómina (Admin)
UC-017: Programar Turnos (Admin)
```

---

### 16.3 Clases (Entidades principales)

```
Clase: Usuario
├── id_usuario: Integer
├── usuario: String
├── contraseña: String
├── rol: Enum
└── activo: Boolean

Clase: Cliente
├── id_cliente: Integer
├── id_usuario: Integer (FK)
├── nombre: String
├── direccion: String
├── puntos: Integer
└── credito: Decimal

Clase: Empleado
├── id_empleado: Integer
├── id_usuario: Integer (FK)
├── nombre: String
├── cargo: String
├── salario_base: Decimal
└── fecha_ingreso: Date

Clase: Producto
├── id_producto: Integer
├── codigo: String
├── nombre: String
├── precio: Decimal
├── stock: Integer
├── categoria: String
└── imagen_url: String

Clase: Venta
├── id_venta: Integer
├── id_cliente: Integer (FK)
├── id_empleado: Integer (FK)
├── fecha: DateTime
├── total: Decimal
├── estado: String
├── metodo_pago: String
└── tipo_entrega: String

Clase: Reparto
├── id_reparto: Integer
├── id_venta: Integer (FK)
├── id_empleado: Integer (FK)
├── estado: String
├── direccion_entrega: String
└── fecha_asignacion: DateTime

Clase: PromocionAvanzada
├── id_promocion: Integer
├── nombre: String
├── tipo: Enum
├── descuento_porcentaje: Decimal
├── fecha_inicio: Date
├── fecha_fin: Date
└── activa: Boolean

Clase: ProgramaLealtad
├── id_programa: Integer
├── nombre: String
├── puntos_por_dolar: Decimal
├── puntos_minimos_canje: Integer
└── activo: Boolean

Clase: Devolucion
├── id_devolucion: Integer
├── id_venta: Integer (FK)
├── id_cliente: Integer (FK)
├── estado: String
├── motivo: String
└── fecha: Date

Clase: TurnoProgramacion
├── id_turno: Integer
├── id_empleado: Integer (FK)
├── id_turno_tipo: Integer (FK)
├── fecha: Date
└── confirmado: Boolean

Clase: NominaDetalle
├── id_detalle: Integer
├── id_periodo: Integer (FK)
├── id_empleado: Integer (FK)
├── sueldo_base: Decimal
├── bonificaciones: Decimal
├── deducciones: Decimal
└── sueldo_neto: Decimal
```

---

### 16.4 Interfaces

```
Interfaz: IAuthService
├── signIn(usuario: string, password: string): Promise<User>
├── signUp(usuario: string, ...): Promise<User>
├── logout(): void
└── getCurrentUser(): User | null

Interfaz: IDataService
├── loadProductos(filtros: any): Promise<Producto[]>
├── loadVentas(filtros: any): Promise<Venta[]>
├── loadClientes(): Promise<Cliente[]>
├── crearVenta(venta: Venta): Promise<Venta>
└── actualizarInventario(id: number, cantidad: number): Promise<void>

Interfaz: ILealtadService
├── calcularPuntosCompra(total: number): number
├── registrarPuntosCompra(idCliente, idVenta, total): Promise<void>
├── obtenerInfoLealtadCliente(idCliente): Promise<any>
└── canjearPuntos(idCliente, puntos): Promise<void>

Interfaz: IPromocionesService
├── obtenerPromocionesActivas(): Promise<Promocion[]>
├── aplicarPromocion(idPromocion, items): Promise<Descuento>
├── generarCupones(idPromocion, cantidad): Promise<string[]>
└── validarCupon(codigo): Promise<boolean>
```

---

### 16.5 Enumeraciones

```
Enum: RolUsuario
├── CLIENTE = 'cliente'
├── EMPLEADO = 'empleado'
├── ADMIN = 'admin'
├── CAJERO = 'cajero'
└── REPARTIDOR = 'repartidor'

Enum: EstadoVenta
├── PENDIENTE = 'pendiente'
├── COMPLETADA = 'completada'
└── CANCELADA = 'cancelada'

Enum: EstadoReparto
├── PENDIENTE = 'Pendiente'
├── EN_RUTA = 'EnRuta'
├── ENTREGADO = 'Entregado'
└── DEVUELTO = 'Devuelto'

Enum: TipoPromocion
├── DESCUENTO = 'descuento'
├── DOS_POR_UNO = '2x1'
├── COMBO = 'combo'
└── CUPON = 'cupon'

Enum: EstadoDevolucion
├── PENDIENTE = 'Pendiente'
├── APROBADA = 'Aprobada'
├── RECHAZADA = 'Rechazada'
└── PROCESADA = 'Procesada'

Enum: EstadoAsistencia
├── PRESENTE = 'Presente'
├── FALTA = 'Falta'
├── PERMISO = 'Permiso'
└── LICENCIA = 'Licencia'
```

---

### 16.6 Herencias

```
No se detectaron herencias de clases tradicionales.

Posibles para mejorar:
├── Pageable (abstract)
│   ├── PromocionAvanzada extends Pageable
│   └── Cupon extends Pageable
│
├── Entidad (abstract)
│   ├── Usuario extends Entidad
│   ├── Producto extends Entidad
│   ├── Venta extends Entidad
│   └── Devolucion extends Entidad
│
└── Empleado (abstract)
    ├── Cajero extends Empleado
    ├── Repartidor extends Empleado
    └── Admin extends Empleado
```

---

### 16.7 Composiciones

```
Venta COMPONE DetalleVenta (1:N)
├── Una Venta siempre contiene 1 o N DetalleVenta
└── DetalleVenta no existe sin Venta

Devolucion COMPONE DevolucionDetalle (1:N)
├── Una Devolucion siempre contiene 1 o N DevolucionDetalle
└── DevolucionDetalle no existe sin Devolucion

PromocionAvanzada COMPONE PromocionDetalle (1:N)
├── Una PromocionAvanzada contiene 1 o N PromocionDetalle
└── PromocionDetalle no existe sin PromocionAvanzada

NominaPeriodo COMPONE NominaDetalle (1:N)
├── Un NominaPeriodo contiene 1 o N NominaDetalle
└── NominaDetalle no existe sin NominaPeriodo
```

---

### 16.8 Agregaciones

```
Cliente AGREGA Venta (1:N)
├── Un Cliente puede tener muchas Ventas
└── Venta puede existir sin Cliente específico

Empleado AGREGA Reparto (1:N)
├── Un Empleado repartidor puede tener muchos Repartos
└── Reparto puede asignarse a otro repartidor

ProgramaLealtad AGREGA PuntosCliente (1:N)
├── Un Programa contiene muchas acumulaciones de puntos
└── Puntos pueden migrar entre programas

Categoria AGREGA Producto (1:N)
├── Una Categoría contiene muchos Productos
└── Producto puede cambiar de categoría
```

---

### 16.9 Dependencias

```
Componente: Cart (useCartStore)
   ├─ depende de: Promociones (aplicar descuentos)
   ├─ depende de: Productos (artículos en carrito)
   └─ depende de: Lealtad (calcular puntos)

Componente: Venta
   ├─ depende de: Cart (items a procesar)
   ├─ depende de: Cliente (datos del comprador)
   ├─ depende de: Empleado (vendedor)
   ├─ depende de: Promociones (descuentos)
   ├─ depende de: Lealtad (puntos)
   └─ depende de: Reparto (si entrega)

Componente: Nómina
   ├─ depende de: Empleado (datos base)
   ├─ depende de: Asistencia (horas trabajadas)
   ├─ depende de: Turnos (validación)
   └─ depende de: Configuracion (parametros)

Componente: Devolución
   ├─ depende de: Venta (origen)
   ├─ depende de: Cliente (solicitante)
   ├─ depende de: Producto (artículos)
   └─ depende de: Politica (validación)
```

---

### 16.10 Componentes (Technical Components)

```
Componentes React:

LoginPage
├── handleSubmit → useAuthStore.signIn()
├── handleChange → estado local
└── renderiza → form de autenticación

ProtectedRoute
├── valida → rol del usuario
├── redirige → /login si no autorizado
└── renderiza → children si autorizado

Carrito.jsx
├── consume → useCartStore
├── consume → promocionesService
├── renderiza → items, descuentos, total
└── acción → crear venta

Catalogo.jsx
├── consume → dataService.loadProductos()
├── renderiza → grid de productos
├── filtros → categoría
└── acción → agregar al carrito

Nomina.jsx
├── consume → nominaService
├── calcula → sueldos netos
├── renderiza → tabla de detalles
└── acción → generar/exportar
```

---

### 16.11 Paquetes / Módulos

```
Paquete: @app/auth
├── useAuthStore.js
├── LoginPage.jsx
├── RegisterPage.jsx
└── ProtectedRoute.jsx

Paquete: @app/carrito
├── useCartStore.js
├── Carrito.jsx
└── CartItem.jsx

Paquete: @app/productos
├── Catalogo.jsx
├── ProductCard.jsx
├── Inventario.jsx
└── dataService.js

Paquete: @app/ventas
├── Cajero.jsx
├── Pedidos.jsx
├── detalleVenta.jsx
└── dataService.js

Paquete: @app/lealtad
├── Lealtad.jsx
├── lealtadService.js
├── ProgramaConfig.jsx
└── CanjeModal.jsx

Paquete: @app/promociones
├── Promociones.jsx
├── PromocionForm.jsx
├── promocionesService.js
└── CuponGenerator.jsx

Paquete: @app/rh
├── Nomina.jsx
├── nominaService.js
├── Turnos.jsx
├── turnosService.js
├── Asistencia.jsx
└── Usuarios.jsx
```

---

### 16.12 Flujos Principales (Sequence)

#### Flujo: Crear Pedido
```
Cliente → Catalogo.jsx
    ↓
Cliente selecciona producto
    ↓
useCartStore.addItem(producto)
    ↓
[Carrito actualizado en localStorage]
    ↓
Cliente va a Carrito.jsx
    ↓
Aplica cupón: promocionesService.validarCupon()
    ↓
[Descuento calculado]
    ↓
Click "Finalizar Compra"
    ↓
lealtadService.calcularPuntosCompra()
    ↓
dataService.crearVenta()
    ↓
INSERT tabla venta + detalle_venta + puntos_cliente
    ↓
Si entrega: dataService.crearReparto()
    ↓
useCartStore.clearCart()
    ↓
Redirige a confirmación
```

#### Flujo: Procesar Devolución
```
Cliente → /cliente/devoluciones
    ↓
devolucionesService.obtenerVentasElegiblesDevolucion()
    ↓
[Filtra ventas últimos 7 días]
    ↓
Cliente selecciona venta y producto
    ↓
Ingresa cantidad y motivo
    ↓
devolucionesService.crearSolicitudDevolucion()
    ↓
INSERT tabla devolucion + devolucion_detalle
    ↓
Admin ve en /empleado/devoluciones
    ↓
Aprueba devolución
    ↓
UPDATE devolucion estado='Procesada'
    ↓
Procesa reembolso
    ↓
UPDATE inventario (suma stock)
```

#### Flujo: Generar Nómina
```
Admin → /empleado/nomina
    ↓
Selecciona período
    ↓
Click "Generar Nómina"
    ↓
nominaService.calcularNominaPeriodo()
    ↓
[Para cada empleado:]
├── Calcula horas trabajadas (asistencia)
├── Suma salario_base
├── Agrega bonificaciones
├── Resta deducciones
└── Calcula sueldo_neto
    ↓
INSERT tabla nomina_detalle
    ↓
Genera reporte PDF
    ↓
Admin visualiza/exporta
```

---

### 16.13 Flujos Alternativos

```
Flujo Alternativo 1: Login Fallido
└── Usuario ingresa credenciales incorrectas
    ├── Sistema valida contra tabla usuario
    ├── No encuentra coincidencia
    ├── Muestra toast.error("Usuario o contraseña incorrectos")
    └── Permanece en LoginPage

Flujo Alternativo 2: Carrito Vacío
└── Cliente intenta finalizar sin items
    ├── Sistema valida getItemCount() > 0
    ├── Falsa validación
    ├── Muestra modal "Agrega productos al carrito"
    └── Redirige a Catalogo

Flujo Alternativo 3: Devolución Rechazada
└── Admin rechaza solicitud de devolución
    ├── Visualiza motivo de rechazo
    ├── Click "Rechazar"
    ├── UPDATE devolucion estado='Rechazada'
    ├── Notifica al cliente
    └── Cierra solicitud

Flujo Alternativo 4: Stock Insuficiente
└── Cajero intenta crear venta con más stock del disponible
    ├── Sistema valida producto.stock >= cantidad
    ├── Falsa validación
    ├── Muestra toast.error("Stock insuficiente")
    └── Reduce cantidad disponible en UI
```

---

### 16.14 Despliegue

#### Arquitectura de Despliegue
```
┌──────────────────────────────────────────────────────────┐
│                   INTERNET / USUARIO                     │
└────────────────────┬─────────────────────────────────────┘
                     │
         ┌───────────┴──────────┐
         │                      │
    ┌────▼─────┐          ┌─────▼────┐
    │   CDN    │          │ Load Bal. │
    │ (Vercel) │          │ (Cloudflare)
    └────┬─────┘          └─────┬────┘
         │                      │
         └───────────┬──────────┘
                     │
         ┌───────────▼──────────┐
         │   Frontend (React)   │
         │ - Vite Build Bundle  │
         │ - Hosted on Vercel   │
         └───────────┬──────────┘
                     │
         ┌───────────▼──────────────────────┐
         │   Backend (Supabase)             │
         ├──────────────────────────────────┤
         │ - API REST                       │
         │ - PostgreSQL Database            │
         │ - Real-time Subscriptions        │
         │ - Authentication (JWT)           │
         │ - Storage (para imágenes)        │
         └────────────┬─────────────────────┘
                      │
         ┌────────────▼────────────┐
         │   External Services    │
         ├────────────────────────┤
         │ - Email (Sendgrid)     │
         │ - SMS (Twilio)         │
         │ - Pagos (Stripe)       │
         │ - Analytics (Mixpanel) │
         └────────────────────────┘
```

#### Proceso de Despliegue
```
1. Desarrollador hace push a main branch
   ↓
2. GitHub Actions ejecuta tests
   ├── npm test
   └── Si falla → rechaza merge
   ↓
3. Tests pasan → Vercel inicia deploy
   ├── npm run build
   ├── Genera bundle optimizado
   └── Deploy automático
   ↓
4. Sitio en vivo: https://minimarketapp.vercel.app
   ↓
5. CDN distribuye assets globalmente
   ↓
6. Usuarios acceden a app
```

#### Ambientes
```
DESARROLLO
├── Supabase Local (Mock DB en localStorage)
├── Vite Dev Server (http://localhost:3000)
├── Hot Module Replacement (HMR)
└── ESLint warnings no bloquean

STAGING
├── Supabase Real (datos de test)
├── Vercel Preview Deployment
├── Tests E2E
└── Code Review requerido

PRODUCCIÓN
├── Supabase Real (datos reales)
├── Vercel Production (CDN global)
├── SSL/TLS Certificate
├── Monitoreo con Sentry
├── Backups automáticos diarios
└── Rollback si falla
```

---

## Conclusión

**MiniMarketWeb** es una aplicación web moderna y bien estructurada que implementa una solución integral para la gestión de un minimarket. La arquitectura limpia, el uso de patrones de diseño establecidos y la separación clara de responsabilidades hacen que el proyecto sea:

✅ **Mantenible**: Código organizado y bien documentado  
✅ **Escalable**: Fácil agregar nuevas funcionalidades  
✅ **Testeable**: Componentes y servicios independientes  
✅ **Performante**: Carga rápida, caché de datos  
✅ **Seguro**: Autenticación basada en roles, validaciones  

Con las recomendaciones técnicas propuestas, el sistema puede evolucionar hacia una solución empresarial robusta y altamente confiable.

---

**Documento Generado**: Junio 17, 2026  
**Versión**: 1.0  
**Autor**: Análisis Arquitectónico Automatizado  
**Estado**: Listo para Generación de Diagramas UML
