# SIPAP: Sistema Integral de Gestión para Papelería

- **Asignatura:** Administración de Bases de Datos
- **Tipo de proyecto:** Proyecto final
- **Tema seleccionado:** Papelería
- **Stack tecnológico:** MySQL, Electron, TypeScript y React
- **Fecha de entrega:** 19 de junio

> Documentación del sistema desarrollado para la administración integral de una papelería mediante una aplicación de escritorio ejecutable. Cubre productos, ventas con ticket, compras con órdenes, inventario, proveedores, clientes, reportes interactivos y administración directa de la base de datos.

## Inicio rápido del repositorio

1. Crear la base de datos usando el archivo [`database/schema.sql`](database/schema.sql).
2. Poblar con datos de prueba usando [`database/seed_data.sql`](database/seed_data.sql) y opcionalmente [`database/seed_data_v2.sql`](database/seed_data_v2.sql).
3. Crear el proyecto Electron + React + TypeScript con Vite.
4. Implementar los módulos principales: autenticación, productos, inventario, ventas, compras, órdenes de compra, reportes, administración y base de datos.
5. Conectar la aplicación a MySQL mediante un servicio de acceso a datos con pool de conexiones.
6. Ejecutar pruebas funcionales y generar el ejecutable con Electron Builder.

## Índice

- [Resumen](#resumen)
- [Abstract](#abstract)
- [Introducción](#introducción)
- [Planteamiento del problema](#planteamiento-del-problema)
- [Objetivos](#objetivos)
- [Justificación](#justificación)
- [Alcance del proyecto](#alcance-del-proyecto)
- [Metodología utilizada](#metodología-utilizada)
- [Roles del equipo](#roles-del-equipo)
- [Análisis del sistema](#análisis-del-sistema)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Requerimientos no funcionales](#requerimientos-no-funcionales)
- [Diseño del sistema](#diseño-del-sistema)
- [Modelo de datos](#modelo-de-datos)
- [Desarrollo de la aplicación](#desarrollo-de-la-aplicación)
- [Pruebas del sistema](#pruebas-del-sistema)
- [Administración de la base de datos](#administración-de-la-base-de-datos)
- [Resultados obtenidos](#resultados-obtenidos)
- [Conclusiones](#conclusiones)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

## Resumen

El presente documento desarrolla el análisis, diseño e implementación de un sistema de escritorio para la administración integral de una papelería, denominado SIPAP. La solución resuelve problemas comunes de control de inventario, registro de ventas con generación automática de ticket, administración de productos y servicios, gestión enriquecida de proveedores, control de compras mediante órdenes, generación de reportes interactivos con consultas filtrables y administración directa de la base de datos. SIPAP utiliza MySQL como sistema gestor de base de datos relacional y una aplicación de escritorio construida con Electron, TypeScript y React, lo que permite generar un ejecutable instalable para los equipos de trabajo de la papelería.

El proyecto aplica conceptos de Administración de Bases de Datos como modelo relacional normalizado, triggers, transacciones, integridad referencial, respaldos, control de acceso por roles y bitácora de auditoría. La arquitectura separa la interfaz gráfica, la lógica de negocio y la capa de persistencia, facilitando el mantenimiento y la escalabilidad del sistema.

*Palabras clave: papelería, inventario, ventas, ticket, MySQL, Electron, React, TypeScript, base de datos relacional, triggers, reportes.*

## Abstract

This document covers the analysis, design, and implementation of a desktop system for the comprehensive management of a stationery store, named SIPAP. The solution addresses common business problems: inventory control, sales registration with automatic ticket generation, product and service management, enriched supplier data, purchase management through purchase orders, interactive reports with combinable filters, and direct database administration. SIPAP uses MySQL as the relational database management system and a desktop application built with Electron, TypeScript, and React, generating an installable executable for the store's workstation.

The project applies Database Administration concepts such as normalized relational modeling, triggers, transactions, referential integrity, backups, role-based access control, and audit logging. The architecture separates the graphical interface, business logic, and persistence layers, facilitating system maintenance and scalability.

*Keywords: stationery store, inventory, sales, ticket, MySQL, Electron, React, TypeScript, relational database, triggers, reports.*

## Introducción

Las papelerías son negocios de alta rotación de productos. En un mismo día pueden venderse libretas, hojas, lápices, plumas, carpetas, cartulinas, pegamentos, impresiones, copias y servicios escolares. Esta variedad genera una necesidad constante de registrar ventas con rapidez, conocer existencias reales, detectar productos próximos a agotarse, controlar proveedores y mantener información confiable para la toma de decisiones.

En muchas papelerías pequeñas o medianas el registro todavía se realiza en libretas, hojas de cálculo o notas físicas. Aunque estos métodos pueden funcionar al inicio, se vuelven ineficientes cuando aumenta el número de productos, clientes, ventas y compras. Los errores de captura, la falta de trazabilidad, la pérdida de información y la ausencia de reportes impiden conocer con precisión el estado del negocio.

Por ello, este proyecto desarrolla una aplicación de escritorio que integra los procesos principales de una papelería y los respalda en una base de datos MySQL. La aplicación se construyó con tecnologías modernas: Electron para empaquetar y ejecutar la aplicación, React para construir la interfaz de usuario y TypeScript para mejorar la mantenibilidad del código. El resultado es un sistema funcional, instalable, con base de datos relacional administrable, consola SQL integrada y reportes con filtros reales aplicados a todas las vistas estadísticas.

## Planteamiento del problema

La papelería objeto de estudio requería un sistema que le permitiera administrar de forma centralizada sus productos, ventas, compras, proveedores e inventario. Los procesos manuales o parcialmente digitalizados provocaban inconsistencias entre las existencias físicas y los registros, retrasos al atender clientes, poca visibilidad sobre productos con mayor venta, dificultades para consultar compras realizadas y ausencia de respaldos estructurados.

La problemática principal consistía en que la información del negocio no estaba integrada en una base de datos diseñada bajo criterios de integridad, normalización y seguridad. Como consecuencia, no era posible obtener reportes confiables de ventas, detectar oportunamente faltantes, analizar el comportamiento del inventario ni controlar adecuadamente los permisos de los usuarios que operan el sistema.

Adicionalmente, el personal necesitaba herramientas accesibles para consultar el catálogo de productos, revisar el historial de ventas y buscar clientes sin necesidad de conocimientos técnicos. Para el administrador, se requería la posibilidad de ejecutar consultas a la base de datos y administrar estructuras como triggers directamente desde la aplicación.

## Objetivos

### Objetivo general

Diseñar y desarrollar una aplicación de escritorio para la gestión integral de una papelería, utilizando MySQL, Electron, TypeScript y React, con el fin de controlar productos, inventario, ventas con ticket, compras con órdenes, proveedores, usuarios y reportes interactivos mediante una base de datos relacional segura, consistente y administrable.

### Objetivos específicos

1. Analizar los procesos principales de una papelería para identificar necesidades de información y reglas de negocio.
2. Definir requerimientos funcionales y no funcionales que orienten el diseño y desarrollo de la aplicación.
3. Diseñar un modelo relacional normalizado que represente productos, categorías, clientes, proveedores, ventas, compras, pagos, órdenes de compra, usuarios y movimientos de inventario.
4. Implementar una aplicación de escritorio con React, TypeScript y Electron que permita operar todos los módulos del sistema.
5. Integrar la aplicación con MySQL para registrar, consultar, actualizar y proteger los datos del negocio.
6. Proponer mecanismos de respaldo, restauración, control de acceso, bitácora y mantenimiento de la base de datos.
7. Diseñar un plan de pruebas que permita validar el correcto funcionamiento del sistema y la integridad de la información.
8. Implementar un módulo de administración directa de la base de datos que permita ejecutar consultas SQL, explorar el esquema de tablas y gestionar triggers.
9. Generar reportes interactivos con filtros combinables que afecten coherentemente todos los paneles de estadísticas.

## Justificación

La automatización de una papelería aporta beneficios operativos y administrativos. Un sistema centralizado reduce errores de captura, agiliza el proceso de venta, mejora el control de existencias y facilita la generación de reportes. Además, permite que los encargados del negocio tomen decisiones basadas en datos, por ejemplo, conocer qué productos se venden más, qué artículos requieren reabastecimiento y cuáles proveedores tienen mayor participación en las compras.

Desde la perspectiva de Administración de Bases de Datos, el proyecto aplica conceptos como modelado entidad-relación, normalización, llaves primarias y foráneas, restricciones, transacciones, índices, vistas, respaldos, control de usuarios y triggers. La selección de MySQL como gestor de base de datos facilita el uso de una tecnología ampliamente utilizada en aplicaciones comerciales, mientras que Electron, React y TypeScript permiten construir una interfaz moderna y empaquetarla como ejecutable de escritorio.

El proyecto es viable porque se enfoca en módulos esenciales y escalables. La versión actual del sistema atiende los procesos más importantes del negocio y deja abierta la posibilidad de incorporar posteriormente facturación fiscal, lector de código de barras, sincronización en la nube, multi-sucursal o integración con servicios de impresión.

## Alcance del proyecto

El alcance contempla una aplicación de escritorio para una papelería de una sucursal. El sistema permite administrar catálogos, ventas con ticket, compras con órdenes de compra, inventario, usuarios, reportes interactivos, administración de la base de datos y respaldos.

### Incluye

- Inicio de sesión con roles de administrador, cajero y encargado de inventario.
- Catálogo de productos con código, nombre, categoría, precio de compra, precio de venta, stock mínimo, estado, foto del producto y campos extendidos (marca, modelo, código de barras, dimensiones, etc.).
- Módulo de Catálogos accesible desde el menú principal con dos pestañas: Proveedores y Clientes.
- Registro y edición de clientes con nombre, teléfono y correo; búsqueda en tiempo real con opción de mostrar inactivos.
- Registro y edición de proveedores con datos fiscales (RFC, razón social), contacto dedicado (nombre, puesto, teléfono y correo directo), dirección completa y condiciones de pago; formulario organizado en cuatro subpestañas.
- Filas de proveedor expandibles en la lista para mostrar datos de contacto y dirección sin abrir un modal.
- Catálogo de productos por proveedor con código del proveedor y precio de catálogo, gestionable desde la subpestaña Catálogo del formulario de proveedor.
- Ventas con selección de cliente, carrito de productos, descuento por línea con toggle entre porcentaje y monto fijo, cálculo automático de subtotal, IVA y total, selección de método de pago.
- Pago mixto con desglose por método (efectivo, tarjeta, transferencia).
- Generación automática de ticket de venta al completar la transacción, con folio, cajero, cliente, líneas de productos, totales y métodos de pago.
- Reimpresión de tickets desde el historial de ventas.
- Órdenes de compra con flujo de creación, aprobación y recepción, folio personalizable y restricción de unicidad.
- Compras directas a proveedores con actualización de existencias.
- Movimientos de inventario por entrada, salida, ajuste, venta y compra.
- Reportes estadísticos con cuatro pestañas: Estadísticas (gráficas e indicadores), Búsqueda de productos, Historial de ventas y Directorio de clientes.
- Filtros de reportes estadísticos aplicados coherentemente en todos los paneles: cajero, categoría, tipo de producto y método de pago.
- Módulo de Administración de Base de Datos (solo administradores): consola SQL con historial, snippets y resultados tabulares; explorador de esquema de tablas con columnas e índices; gestión de triggers (listar, ver definición, crear y eliminar).
- Respaldos de la base de datos con registro de fecha y ubicación.
- Generación de ejecutable mediante Electron para Windows.

### No incluye en la versión actual

- Facturación fiscal electrónica (CFDI).
- Sincronización en la nube entre varias sucursales.
- Aplicación móvil independiente.
- Integración directa con terminal bancaria.
- Control avanzado de nómina o contabilidad completa.
- Multi-sucursal o gestión de almacenes múltiples.

## Metodología utilizada

La metodología seleccionada es incremental con apoyo de prácticas ágiles. Esta decisión permite dividir el proyecto en módulos funcionales, validar cada módulo y mejorar el sistema conforme se revisan los avances. El desarrollo incremental es adecuado porque la papelería requiere obtener una versión funcional con los procesos esenciales antes de incorporar mejoras avanzadas.

| **Fase**     | **Descripción**                                                                                    |
|--------------|----------------------------------------------------------------------------------------------------|
| Análisis     | Levantamiento de necesidades, identificación de actores, reglas de negocio y requerimientos.       |
| Diseño       | Elaboración del modelo de datos, arquitectura, interfaces principales y flujos de operación.       |
| Construcción | Programación de módulos en React y TypeScript, integración con Electron y conexión con MySQL.      |
| Pruebas      | Validación de formularios, operaciones CRUD, transacciones de venta y compra, reportes y permisos. |
| Entrega      | Documentación, presentación ejecutiva, video demostrativo, repositorio y ejecutable.               |

Cada incremento se organiza alrededor de un conjunto de historias de usuario. Al finalizar cada incremento se revisa que las tablas, relaciones, formularios y consultas cumplan las reglas definidas. Las pruebas se realizan tanto a nivel de interfaz como a nivel de base de datos para verificar integridad referencial y consistencia de operaciones.

## Roles del equipo

| **Rol**       | **Responsabilidades**                                                                                   |
|---------------|---------------------------------------------------------------------------------------------------------|
| Analista      | Levanta requerimientos, define reglas de negocio, casos de uso, alcance y criterios de aceptación.      |
| Diseñador     | Diseña interfaces, experiencia de usuario, flujo de pantallas, prototipos y estructura visual.          |
| Desarrollador | Implementa la aplicación en Electron, TypeScript y React; integra consultas y servicios con MySQL.      |
| Tester        | Diseña y ejecuta pruebas funcionales, pruebas de datos, validaciones, evidencias y reporte de defectos. |

Aunque cada integrante asume un rol principal, todos los miembros colaboran en la revisión del modelo de datos y en la validación de la documentación final.

## Análisis del sistema

### Actores del sistema

| **Actor**               | **Descripción**                                                                                                    |
|-------------------------|--------------------------------------------------------------------------------------------------------------------|
| Administrador           | Gestiona usuarios, productos, proveedores, compras, reportes, base de datos, respaldos y configuraciones.          |
| Cajero                  | Registra ventas, consulta productos, genera e imprime tickets, aplica descuentos y visualiza ventas del día.       |
| Encargado de inventario | Revisa existencias, registra ajustes, aprueba y recibe órdenes de compra, verifica productos con stock bajo.       |
| Cliente                 | Compra productos o servicios; sus datos pueden registrarse para historial, ticket personalizado o comprobantes.    |
| Proveedor               | Suministra productos a la papelería; se registra con datos fiscales, de contacto y catálogo de productos propios.  |

### Reglas de negocio

1. No se puede vender un producto si su existencia disponible es menor que la cantidad solicitada.
2. Todo producto debe pertenecer a una categoría activa.
3. El precio de venta no debe ser menor al precio de compra, excepto cuando se registre una promoción autorizada.
4. Cada venta debe estar asociada a un usuario responsable (cajero); opcionalmente puede vincularse a un cliente registrado.
5. Las compras a proveedores aumentan existencias y generan movimientos de inventario de tipo entrada.
6. Las ventas disminuyen existencias y generan movimientos de inventario de tipo salida.
7. Los ajustes manuales de inventario requieren motivo y usuario responsable.
8. El sistema debe conservar historial de ventas y compras; no se borra físicamente una operación, se cancela con motivo registrado.
9. Los productos inactivos no se muestran en ventas nuevas, pero permanecen en reportes históricos.
10. El corte de caja consolida ventas por usuario y rango de fecha, desglosando por método de pago.
11. Los descuentos en ventas se gestionan por línea de producto; el sistema almacena el monto descontado en valor monetario independientemente de si se capturó como porcentaje o valor fijo.
12. El ticket de venta se genera automáticamente al completar la transacción y queda disponible para reimpresión en el historial de ventas.
13. Las operaciones SQL ejecutadas desde la consola de administración registran el usuario ejecutor, la sentencia abreviada y la hora en el log del sistema; solo están disponibles para el rol de administrador.
14. Los triggers de base de datos son parte del esquema administrable; solo el administrador puede crearlos o eliminarlos desde la interfaz del sistema.
15. El folio de una orden de compra, si se asigna, debe ser único en el sistema para evitar duplicados en el control de compras.
16. Los filtros aplicados en la pantalla de reportes estadísticos afectan coherentemente todos los paneles visibles: ingresos por día, ingresos por categoría, métodos de pago, productos más vendidos, cajeros y análisis de proveedores.
17. Los datos fiscales de un proveedor (RFC, razón social) son opcionales pero quedan disponibles para futuras integraciones con facturación.
18. El pago mixto debe desglosarse por cada método utilizado en la misma venta; el total de los pagos debe cubrir el total de la venta antes de permitir el registro.

## Requerimientos funcionales

| **ID** | **Módulo**                      | **Descripción**                                                                                                                                           |
|--------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| RF-01  | Autenticación                   | El sistema debe permitir iniciar sesión con usuario y contraseña.                                                                                         |
| RF-02  | Roles                           | El sistema debe asignar permisos por rol: administrador, cajero y encargado de inventario.                                                                |
| RF-03  | Gestión de usuarios             | El administrador debe crear, editar, activar, desactivar y consultar usuarios.                                                                            |
| RF-04  | Catálogo de categorías          | El sistema debe permitir registrar categorías de productos como útiles escolares, oficina, arte, impresión y papelería general.                           |
| RF-05  | Gestión de productos            | El sistema debe permitir registrar productos con código, nombre, descripción, categoría, precio de compra, precio de venta, stock, stock mínimo y foto.   |
| RF-06  | Búsqueda de productos           | El sistema debe buscar productos por código, nombre, categoría o estado en cualquier módulo que los requiera.                                             |
| RF-07  | Control de stock                | El sistema debe mostrar existencias actuales y alertas de productos con stock por debajo del mínimo.                                                      |
| RF-08  | Clientes                        | El sistema debe registrar clientes con nombre, teléfono, correo y datos opcionales para historial de ventas.                                             |
| RF-09  | Proveedores básicos             | El sistema debe registrar proveedores con nombre, teléfono, correo, dirección y estado activo o inactivo.                                                |
| RF-10  | Ventas                          | El cajero debe registrar ventas seleccionando productos, cantidades, método de pago y opcionalmente un cliente.                                           |
| RF-11  | Descuento por línea             | Cada línea del carrito de venta debe permitir aplicar un descuento en porcentaje o en monto fijo, con toggle entre ambos modos.                          |
| RF-12  | Pago mixto desglosado           | Cuando el método de pago es mixto, el sistema debe registrar el monto y referencia de cada método utilizado (efectivo, tarjeta, transferencia).          |
| RF-13  | Ticket de venta                 | Al completar una venta, el sistema debe generar automáticamente un ticket con folio, fecha, cajero, cliente, líneas de producto, totales y pagos.        |
| RF-14  | Cancelación de ventas           | El administrador debe cancelar ventas con motivo registrado, actualizando inventario mediante movimiento inverso.                                         |
| RF-15  | Compras                         | El sistema debe registrar compras a proveedores y actualizar automáticamente las existencias de los productos recibidos.                                  |
| RF-16  | Detalle de compras              | Cada compra debe conservar los productos, cantidades, costos unitarios y subtotal por línea.                                                              |
| RF-17  | Órdenes de compra               | El sistema debe gestionar el ciclo completo de órdenes: creación, aprobación y recepción, con flujo de estados y control de cantidades recibidas.        |
| RF-18  | Folio de orden de compra        | El sistema debe permitir asignar un folio personalizado a cada orden de compra, garantizando su unicidad en la base de datos.                            |
| RF-19  | Movimientos de inventario       | El sistema debe registrar entradas, salidas, ajustes, cancelaciones, ventas y compras como movimientos históricos con usuario y fecha.                   |
| RF-20  | Ajustes de inventario           | El encargado debe registrar ajustes con motivo, usuario responsable y fecha de aplicación.                                                               |
| RF-21  | Reportes estadísticos           | El sistema debe mostrar indicadores de ingresos, ventas, compras, margen estimado, cajeros, productos y proveedores con filtros combinables.             |
| RF-22  | Filtros de reportes coherentes  | Los filtros de cajero, categoría, tipo de producto y método de pago deben afectar todos los paneles estadísticos simultáneamente.                       |
| RF-23  | Búsqueda de productos en reportes | La sección de reportes debe incluir una pestaña para buscar productos y servicios del catálogo por nombre, código, categoría, tipo y estado de stock. |
| RF-24  | Historial de ventas en reportes | La sección de reportes debe incluir una pestaña para consultar ventas por rango de fecha con resumen del periodo y acceso al ticket de cada venta.      |
| RF-25  | Reimpresión de tickets          | El usuario debe poder reimprimir o visualizar el ticket de cualquier venta del historial, con opción de enviar a impresora.                              |
| RF-26  | Directorio de clientes en reportes | La sección de reportes debe incluir una pestaña para buscar clientes registrados por nombre con sus datos de contacto y estado.                      |
| RF-27  | Proveedores enriquecidos        | El sistema debe registrar datos fiscales del proveedor: RFC, razón social, condiciones de pago, colonia, ciudad, estado y código postal.                |
| RF-28  | Contacto del proveedor          | El sistema debe registrar un contacto dedicado por proveedor con nombre, puesto, teléfono y correo del contacto comercial.                              |
| RF-29  | Catálogo proveedor-producto     | El sistema debe permitir registrar qué productos ofrece cada proveedor, con código de proveedor y precio de catálogo del proveedor.                     |
| RF-30  | Corte de caja                   | El sistema debe generar un corte de caja por usuario y periodo con total vendido, desglose por métodos de pago y operaciones canceladas.                |
| RF-31  | Respaldos                       | El administrador debe generar respaldos de la base de datos y registrar la fecha y ubicación del último respaldo.                                        |
| RF-32  | Auditoría                       | El sistema debe guardar bitácora de inicio de sesión, cambios críticos y operaciones sensibles con usuario, fecha y descripción.                        |
| RF-33  | Configuración                   | El sistema debe permitir configurar nombre de la papelería, impuestos, moneda y datos para el ticket.                                                   |
| RF-34  | Servicios                       | El sistema debe registrar servicios de impresión, copias o engargolado como productos vendibles de tipo servicio.                                       |
| RF-35  | Dashboard                       | El sistema debe mostrar indicadores de ventas del día, productos bajos, compras recientes y total en caja al iniciar sesión.                            |
| RF-36  | Validaciones                    | El sistema debe validar campos obligatorios, formatos, cantidades positivas y precios válidos antes de guardar cualquier operación.                     |
| RF-37  | Consola SQL                     | El módulo de administración de base de datos debe proveer una consola para ejecutar sentencias SQL (SELECT, INSERT, UPDATE, DELETE, DDL) con resultados tabulares. |
| RF-38  | Historial de consultas SQL      | La consola SQL debe conservar un historial de las últimas consultas ejecutadas por el usuario para reutilizarlas rápidamente.                           |
| RF-39  | Snippets de SQL                 | La consola SQL debe ofrecer fragmentos de consulta predefinidos para las operaciones más comunes de la papelería.                                       |
| RF-40  | Explorador de esquema           | El módulo de administración debe mostrar la lista de tablas de la base de datos con filas estimadas, tamaño, motor y collation.                         |
| RF-41  | Detalle de columnas             | Al seleccionar una tabla en el explorador, el sistema debe mostrar sus columnas con tipo, nulabilidad, llave, valor por defecto, extra y comentario.    |
| RF-42  | Gestión de triggers             | El sistema debe listar todos los triggers de la base de datos, mostrar su definición completa y permitir crearlos o eliminarlos mediante confirmación.   |
| RF-43  | Control de acceso a base de datos | El módulo de administración de base de datos debe estar restringido exclusivamente al rol de administrador.                                            |
| RF-44  | Módulo Catálogos                | La aplicación debe contar con un módulo dedicado de Catálogos, accesible desde el menú principal, con dos pestañas: Proveedores y Clientes.          |
| RF-45  | Formulario de proveedor enriquecido | El formulario de proveedor debe organizarse en cuatro subpestañas: General (nombre, razón social, RFC, teléfono, correo, condiciones de pago), Contacto (persona dedicada con nombre, puesto, teléfono y correo directo), Dirección (calle, colonia, ciudad, estado y CP) y Catálogo (gestión de productos del proveedor con código y precio de lista). |
| RF-46  | Vista expandible de proveedor   | En la lista de proveedores, cada fila debe ser expandible para mostrar en línea el contacto, la dirección y el correo del proveedor sin abrir un modal. |
| RF-47  | Gestión de clientes desde Catálogos | La pestaña Clientes del módulo Catálogos debe permitir registrar, editar, buscar y desactivar clientes con nombre, teléfono y correo.            |
| RF-48  | Búsqueda de proveedores         | El módulo Catálogos debe permitir buscar proveedores por nombre comercial, razón social o RFC, con opción de mostrar u ocultar proveedores inactivos. |

## Requerimientos no funcionales

| **ID** | **Categoría**         | **Descripción**                                                                                                                                      |
|--------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| RNF-01 | Usabilidad            | La interfaz debe ser clara, con formularios simples, mensajes comprensibles y navegación por módulos con pestañas.                                   |
| RNF-02 | Rendimiento           | Las búsquedas comunes deben responder en menos de tres segundos con una base inicial de al menos 5,000 productos.                                    |
| RNF-03 | Disponibilidad        | El sistema debe funcionar de forma local mientras el equipo y el servidor MySQL estén disponibles.                                                   |
| RNF-04 | Seguridad             | Las contraseñas deben almacenarse con hash seguro (bcrypt), nunca en texto plano.                                                                   |
| RNF-05 | Control de acceso     | Los usuarios solo deben acceder a las funciones autorizadas por su rol; los intentos de acceso no autorizado deben ser rechazados con mensaje claro. |
| RNF-06 | Integridad            | La base de datos debe usar llaves primarias, foráneas, restricciones NOT NULL, UNIQUE y CHECK cuando aplique.                                        |
| RNF-07 | Consistencia          | Las ventas y compras deben ejecutarse como transacciones para evitar diferencias entre operaciones e inventario.                                     |
| RNF-08 | Mantenibilidad        | El código debe organizarse por módulos, servicios, componentes y tipos TypeScript reutilizables con separación clara entre capas.                    |
| RNF-09 | Escalabilidad         | El diseño debe permitir agregar más sucursales, lector de código de barras o facturación en versiones futuras.                                      |
| RNF-10 | Portabilidad          | La aplicación debe empaquetarse como ejecutable instalable mediante Electron Builder para equipos de escritorio compatibles.                         |
| RNF-11 | Compatibilidad        | El sistema debe funcionar en Windows como plataforma principal.                                                                                      |
| RNF-12 | Respaldo              | Debe existir un procedimiento documentado para respaldo y restauración de la base de datos.                                                          |
| RNF-13 | Trazabilidad          | Las operaciones críticas deben registrar usuario, fecha, hora y tipo de acción en bitácora.                                                         |
| RNF-14 | Confiabilidad         | El sistema debe mostrar mensajes de error controlados y evitar cierres inesperados ante datos inválidos o errores de red con MySQL.                  |
| RNF-15 | Accesibilidad         | La interfaz debe mantener contraste suficiente, etiquetas claras y navegación con teclado en formularios principales.                               |
| RNF-16 | Legalidad             | El sistema debe proteger datos personales básicos de clientes y proveedores mediante permisos y respaldos seguros.                                   |
| RNF-17 | Calidad de datos      | Los catálogos deben evitar duplicados mediante códigos únicos y validaciones; las órdenes de compra con folio deben ser únicas.                     |
| RNF-18 | Observabilidad        | El sistema debe registrar errores técnicos y las consultas SQL ejecutadas por administradores para facilitar mantenimiento y auditoría.              |
| RNF-19 | Recuperación          | Ante una falla durante una venta o compra, la transacción debe revertirse completamente sin dejar datos parciales.                                  |
| RNF-20 | Documentación         | El proyecto debe incluir guía de instalación, scripts de base de datos, descripción de módulos y requerimientos actualizados.                       |
| RNF-21 | Auditoría de consultas| Toda sentencia SQL ejecutada desde la consola de administración debe registrar el nombre del usuario, la sentencia (primeros 120 caracteres) y la hora de ejecución. |
| RNF-22 | Coherencia de reportes| Los filtros aplicados en la pantalla de reportes deben afectar simultáneamente todos los paneles estadísticos, sin excepciones.                    |

## Diseño del sistema

### Stack tecnológico

| **Tecnología**    | **Uso dentro del proyecto**                                                                                              |
|-------------------|--------------------------------------------------------------------------------------------------------------------------|
| MySQL 8           | Sistema gestor de base de datos relacional para almacenar productos, usuarios, ventas, compras, inventario y reportes.   |
| Electron          | Marco para construir una aplicación de escritorio a partir de tecnologías web y generar un ejecutable instalable.        |
| TypeScript        | Lenguaje principal para reducir errores mediante tipado estático en interfaz, servicios y lógica de negocio.             |
| React 19          | Biblioteca para construir interfaces de usuario modulares, componentes reutilizables y pantallas dinámicas.              |
| Node.js           | Entorno requerido por Electron para ejecutar procesos locales, empaquetado, conexión y servicios de la aplicación.       |
| electron-vite     | Herramienta de compilación y desarrollo rápido para el proyecto Electron con TypeScript y React.                         |
| mysql2/promise    | Conector para comunicación entre el proceso principal de Electron y la base de datos MySQL.                              |
| TanStack Query    | Gestión de estado del servidor en el renderer: caché, sincronización y reintentos automáticos.                           |
| Zod               | Validación de esquemas de datos en la capa compartida y en los manejadores IPC del proceso principal.                    |
| Recharts          | Biblioteca de gráficas de barras y líneas para los reportes estadísticos.                                                |
| Electron Builder  | Herramienta para empaquetar la aplicación como instalador o ejecutable.                                                  |

La arquitectura separa la interfaz gráfica (renderer), la lógica de negocio (proceso principal / IPC handlers) y la persistencia (MySQL). React presenta las pantallas, TypeScript define tipos y validaciones, Electron ejecuta la aplicación de escritorio, IPC maneja la comunicación segura entre capas y MySQL almacena los datos. Esta separación facilita el mantenimiento, la validación y el crecimiento del proyecto.

### Módulos principales

| **Módulo**            | **Función**                                                                                                                        |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Autenticación         | Inicio de sesión, cierre de sesión y control de permisos por rol.                                                                 |
| Dashboard             | Indicadores rápidos: ventas del día, productos con stock bajo, compras recientes y total en caja.                                  |
| Productos             | Alta, consulta, modificación, inactivación, búsqueda y foto de productos y servicios.                                             |
| Inventario            | Existencias actuales, movimientos históricos, ajustes manuales y alertas por stock mínimo.                                        |
| Ventas                | Registro de venta con carrito dual-panel, descuento por línea (% o $), pago mixto, ticket automático y panel de ventas del día.   |
| Compras               | Registro de compras directas a proveedores con actualización de existencias.                                                      |
| Órdenes de compra     | Gestión del ciclo completo: creación, aprobación, recepción y folio único.                                                        |
| Catálogos             | Módulo unificado con dos pestañas: Proveedores (gestión completa con datos fiscales, contacto, dirección y catálogo de productos del proveedor; filas expandibles con detalle inline; formulario de 4 subpestañas) y Clientes (directorio con alta, edición, búsqueda y desactivación).                     |
| Reportes              | Cuatro pestañas: Estadísticas (gráficas e indicadores con filtros reales), Búsqueda de productos, Historial de ventas, Clientes.  |
| Administración        | Usuarios, respaldos, configuración del negocio y bitácora.                                                                        |
| Base de datos         | Consola SQL con historial y snippets, explorador de esquema de tablas y gestión de triggers (exclusivo para administradores).     |

### Casos de uso principales

| **ID** | **Caso de uso**                        | **Actor**     | **Resultado esperado**                                                                                        |
|--------|----------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------|
| CU-01  | Iniciar sesión                         | Usuario       | El usuario ingresa credenciales; el sistema valida y muestra el menú permitido según su rol.                  |
| CU-02  | Registrar producto                     | Administrador | Se capturan datos del producto incluyendo foto y se almacena en el catálogo.                                  |
| CU-03  | Registrar venta con descuento          | Cajero        | Se agregan productos al carrito con descuento por línea (% o $), se cobra y se actualiza inventario.         |
| CU-04  | Registrar venta con pago mixto         | Cajero        | El cajero registra montos por cada método de pago; el sistema valida que cubran el total antes de confirmar.  |
| CU-05  | Generar e imprimir ticket de venta     | Cajero        | Al completar la venta, el ticket se genera automáticamente con todos los datos y puede imprimirse.            |
| CU-06  | Reimprimir ticket desde historial      | Cajero / Admin| El usuario consulta el historial de ventas por fecha, selecciona una venta y visualiza o imprime su ticket.   |
| CU-07  | Registrar compra directa               | Admin / Encargado | Se selecciona proveedor, productos y cantidades; el sistema aumenta existencias y registra movimientos.    |
| CU-08  | Gestionar orden de compra              | Admin / Encargado | Se crea la orden con folio, se aprueba y se registra la recepción con cantidades reales recibidas.         |
| CU-09  | Consultar inventario bajo              | Encargado     | El sistema muestra productos cuyo stock está por debajo del mínimo con alertas visuales.                      |
| CU-10  | Filtrar reportes estadísticos          | Administrador | El usuario selecciona cajero, categoría, tipo y método de pago; todos los paneles se actualizan coherentemente. |
| CU-11  | Buscar productos desde reportes        | Usuario       | El usuario escribe texto o aplica filtros en la pestaña Productos y obtiene el catálogo filtrado con precios y stock. |
| CU-12  | Consultar historial de ventas          | Administrador | El usuario filtra por periodo, consulta la lista de ventas con resumen y accede al ticket de cada una.        |
| CU-13  | Buscar clientes registrados            | Cajero / Admin| El usuario busca clientes por nombre y obtiene su información de contacto y estado.                           |
| CU-14  | Ejecutar consulta SQL                  | Administrador | El administrador escribe o selecciona una sentencia SQL, la ejecuta y visualiza resultados en tabla o estado de filas afectadas. |
| CU-15  | Explorar esquema de tablas             | Administrador | El administrador navega por la lista de tablas de la base de datos y consulta las columnas, tipos e índices de cada una. |
| CU-16  | Crear trigger de base de datos         | Administrador | El administrador escribe el DDL de un nuevo trigger, lo crea y verifica que aparezca en la lista de triggers.  |
| CU-17  | Eliminar trigger de base de datos      | Administrador | El administrador selecciona un trigger, confirma la eliminación y el sistema lo elimina de la base de datos.   |
| CU-18  | Generar respaldo                       | Administrador | El sistema ejecuta el respaldo de la base de datos y registra fecha y ubicación del archivo generado.          |
| CU-19  | Registrar o editar proveedor con datos fiscales | Admin / Encargado | El usuario abre el formulario de proveedor, completa nombre comercial, razón social, RFC, datos de contacto y dirección en subpestañas, y guarda los cambios. |
| CU-20  | Gestionar catálogo de productos del proveedor | Admin / Encargado | Desde la subpestaña Catálogo de un proveedor existente, el usuario agrega productos con código y precio de lista del proveedor, o los elimina del catálogo. |
| CU-21  | Registrar o editar cliente             | Cajero / Admin | El usuario captura el nombre, teléfono y correo de un cliente nuevo, o edita los datos de uno existente desde la pestaña Clientes del módulo Catálogos. |
| CU-22  | Buscar proveedor por RFC o razón social | Administrador | El administrador escribe texto en el buscador del módulo Catálogos y el sistema filtra proveedores por nombre comercial, razón social o RFC en tiempo real. |

## Modelo de datos

El modelo de datos se diseñó como una base relacional normalizada en tercera forma normal. Las entidades principales representan los objetos del negocio: usuarios, roles, clientes, proveedores, categorías, productos, ventas, compras, órdenes de compra, pagos, cortes de caja y movimientos de inventario. Las relaciones conservan historial y mantienen integridad entre operaciones y existencias.

### Entidades principales

| **Entidad**             | **Propósito**                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------------|
| rol                     | Define permisos generales para grupos de usuarios.                                                        |
| usuario                 | Almacena credenciales, datos de acceso, foto de perfil y rol del operador.                               |
| cliente                 | Registra clientes frecuentes o genéricos para historial de ventas y ticket personalizado.                 |
| proveedor               | Registra proveedores con datos fiscales, contacto dedicado, dirección y condiciones de pago.              |
| proveedor_producto      | Relaciona proveedores con los productos que ofrecen, con código y precio de catálogo propios.             |
| categoria               | Agrupa productos y servicios del catálogo.                                                                |
| producto                | Contiene datos comerciales, precio de compra y venta, existencias, foto y campos extendidos.             |
| venta                   | Encabezado de cada operación de venta con cliente, cajero, totales y estado.                             |
| detalle_venta           | Productos vendidos en cada venta con precio aplicado, descuento y subtotal por línea.                    |
| pago                    | Uno o más registros de pago por venta, soportando métodos múltiples con referencia por transacción.      |
| orden_compra            | Solicitud formal de compra con folio único, proveedor, fechas, estado y total estimado.                  |
| detalle_orden_compra    | Líneas de productos de la orden con cantidades solicitadas, recibidas y costo estimado.                  |
| compra                  | Registro de compra efectiva a proveedor, vinculada opcionalmente a una orden de compra.                  |
| detalle_compra          | Productos incluidos en cada compra con cantidad, costo unitario y subtotal.                              |
| movimiento_inventario   | Historial completo de entradas, salidas, ajustes, cancelaciones, ventas y compras con stock anterior y nuevo. |
| corte_caja              | Resumen de ventas por usuario y periodo con desglose por método de pago.                                 |
| bitacora                | Registro de acciones relevantes del sistema: login, cambios críticos y operaciones sensibles.            |
| configuracion           | Parámetros del negocio: nombre de la papelería, tasa de IVA, moneda y datos del ticket.                  |

### Relaciones clave del modelo

| **Relación**                    | **Cardinalidad** | **Descripción**                                                                    |
|---------------------------------|------------------|------------------------------------------------------------------------------------|
| usuario — venta                 | 1 a N            | Un usuario registra muchas ventas.                                                 |
| cliente — venta                 | 1 a N (opcional) | Un cliente puede tener muchas ventas; la venta puede existir sin cliente.          |
| venta — detalle_venta           | 1 a N            | Una venta contiene uno o más productos vendidos.                                   |
| venta — pago                    | 1 a N            | Una venta puede tener uno o varios registros de pago (pago mixto).                 |
| proveedor — compra              | 1 a N            | Un proveedor puede tener muchas compras registradas.                               |
| orden_compra — detalle_oc       | 1 a N            | Una orden de compra contiene uno o más productos solicitados.                      |
| orden_compra — compra           | 1 a 1 (opcional) | Una compra puede originarse de una orden previa o registrarse directamente.        |
| proveedor — proveedor_producto  | 1 a N            | Un proveedor puede ofrecer muchos productos de la papelería.                       |
| producto — proveedor_producto   | 1 a N            | Un producto puede ser ofrecido por varios proveedores.                             |
| producto — movimiento_inventario| 1 a N            | Cada producto tiene un historial de movimientos de inventario.                     |

### Diccionario de datos resumido

| **Tabla**               | **Campo**           | **Tipo**           | **Descripción**                                          |
|-------------------------|---------------------|--------------------|----------------------------------------------------------|
| usuario                 | id_usuario          | INT PK AI          | Identificador único del usuario.                         |
| usuario                 | id_rol              | INT FK             | Rol asignado al usuario.                                 |
| usuario                 | username            | VARCHAR(50) UNIQUE | Nombre de acceso al sistema.                             |
| usuario                 | password_hash       | VARCHAR(255)       | Contraseña protegida mediante hash bcrypt.               |
| proveedor               | rfc                 | VARCHAR(13)        | RFC fiscal del proveedor (opcional).                     |
| proveedor               | razon_social        | VARCHAR(150)       | Razón social del proveedor (opcional).                   |
| proveedor               | condiciones_pago    | VARCHAR(60)        | Términos de pago acordados con el proveedor.             |
| proveedor_producto      | id_proveedor        | INT FK             | Proveedor que ofrece el producto.                        |
| proveedor_producto      | id_producto         | INT FK             | Producto ofrecido por el proveedor.                      |
| proveedor_producto      | codigo_proveedor    | VARCHAR(80)        | Código interno del proveedor para este producto.         |
| proveedor_producto      | precio_catalogo     | DECIMAL(10,2)      | Precio de lista del proveedor.                           |
| producto                | codigo              | VARCHAR(50) UNIQUE | Código interno o código de barras del producto.          |
| producto                | precio_compra       | DECIMAL(10,2)      | Costo unitario de adquisición.                           |
| producto                | precio_venta        | DECIMAL(10,2)      | Precio al público.                                       |
| producto                | stock               | INT                | Existencia disponible actual.                            |
| producto                | stock_minimo        | INT                | Punto de reorden para alertas de stock bajo.             |
| producto                | es_servicio         | BOOLEAN            | Distingue productos físicos de servicios.                |
| venta                   | id_venta            | INT PK AI          | Identificador de la venta.                               |
| venta                   | id_cliente          | INT FK (nullable)  | Cliente asociado a la venta (opcional).                  |
| venta                   | subtotal            | DECIMAL(10,2)      | Suma de subtotales de línea antes de impuestos.          |
| venta                   | descuento           | DECIMAL(10,2)      | Total de descuentos aplicados en la venta.               |
| venta                   | impuesto            | DECIMAL(10,2)      | Impuesto (IVA) calculado sobre la base gravable.         |
| venta                   | total               | DECIMAL(10,2)      | Total final pagado por el cliente.                       |
| detalle_venta           | descuento           | DECIMAL(10,2)      | Monto descontado por línea de producto.                  |
| pago                    | id_pago             | INT PK AI          | Identificador del registro de pago.                      |
| pago                    | metodo              | ENUM               | Método de pago: EFECTIVO, TARJETA, TRANSFERENCIA, MIXTO. |
| pago                    | monto               | DECIMAL(10,2)      | Monto pagado con este método.                            |
| pago                    | referencia          | VARCHAR(80)        | Referencia de transacción (folio de transferencia, etc.) |
| orden_compra            | folio               | VARCHAR(40) UNIQUE | Folio personalizable único de la orden de compra.        |
| orden_compra            | estado              | ENUM               | BORRADOR, APROBADA, RECIBIDA, CANCELADA.                 |
| detalle_orden_compra    | cantidad_solicitada | INT                | Cantidad pedida al proveedor.                            |
| detalle_orden_compra    | cantidad_recibida   | INT                | Cantidad efectivamente recibida al momento de cerrar.    |
| movimiento_inventario   | tipo                | ENUM               | ENTRADA, SALIDA, AJUSTE, VENTA, COMPRA, CANCELACION.     |
| bitacora                | accion              | VARCHAR(80)        | Tipo de operación registrada para auditoría.             |

### Normalización

El modelo se implementa en tercera forma normal. Cada tabla representa una entidad o relación específica; los datos repetitivos se separan en catálogos; los detalles de ventas y compras se almacenan en tablas intermedias; y las llaves foráneas evitan duplicidad e inconsistencias. Esta estructura reduce redundancia, facilita consultas confiables y soporta la generación de reportes complejos con múltiples JOINs.

## Desarrollo de la aplicación

### Estructura del repositorio

```text
sipap/
├── package.json
├── electron.vite.config.ts
├── tsconfig.json
├── src/
│   ├── main/                       # Proceso principal de Electron
│   │   ├── main.ts                 # Punto de entrada, protocolo sipap-asset://
│   │   ├── preload.ts              # API segura expuesta al renderer
│   │   ├── CORE/
│   │   │   ├── database/           # Pool de conexiones MySQL
│   │   │   ├── ipc/                # Registro de handlers IPC
│   │   │   ├── logging/            # Logger de la aplicación
│   │   │   └── session/            # Gestión de sesión activa
│   │   └── MODULES/
│   │       ├── ADMINISTRACION/     # Handlers de usuarios, config, backup y base de datos
│   │       ├── AUTENTICACION/      # Auth y perfil de usuario
│   │       ├── CATALOGOS/          # Clientes y proveedores
│   │       ├── COMPRAS/            # Compras y órdenes de compra
│   │       ├── DASHBOARD/
│   │       ├── INVENTARIO/
│   │       ├── PRODUCTOS/
│   │       ├── REPORTES/
│   │       └── VENTAS/
│   ├── renderer/                   # Aplicación React
│   │   ├── App.tsx                 # Router principal
│   │   ├── CORE/
│   │   │   ├── components/         # Componentes de UI reutilizables
│   │   │   ├── layout/             # AppShell con sidebar
│   │   │   └── state/              # Estado global de autenticación
│   │   ├── MODULES/                # Páginas y componentes por módulo
│   │   └── styles.css
│   └── shared/
│       ├── CORE/                   # IPC channels, API types, schemas comunes
│       └── MODULES/                # Schemas y tipos por módulo
└── database/
    ├── schema.sql                  # DDL completo de la base de datos
    ├── seed_data.sql               # Datos iniciales de prueba
    └── seed_data_v2.sql            # Datos adicionales (ventas, compras, stock bajo)
```

### Pantallas principales

| **Pantalla**        | **Descripción**                                                                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Login               | Acceso seguro por usuario y contraseña; muestra mensaje de error controlado ante credenciales incorrectas.                                       |
| Dashboard           | Indicadores rápidos: ventas del día, productos bajos en stock, compras recientes y accesos directos a los módulos principales.                   |
| Productos           | Tabla con búsqueda y filtros, formulario de alta y edición con todos los campos extendidos, carga de foto del producto y estado activo/inactivo.  |
| Ventas              | Panel izquierdo: buscador de productos, carrito con `QtyStepper` y descuento por línea (toggle % / $), selección de cliente, método de pago y botón registrar. Panel derecho: lista de ventas del día. Modal de ticket post-venta con botón imprimir. |
| Compras             | Lista de compras por periodo con acceso al detalle de cada una.                                                                                  |
| Órdenes de compra   | Lista de órdenes con estado visual; formulario de nueva orden con campo folio, proveedor, productos y cantidades; pantalla de detalle con flujo de aprobación y recepción. |
| Inventario          | Movimientos históricos con filtros, formulario de ajuste manual con motivo y alertas de productos bajo el mínimo.                                |
| Reportes            | Cuatro pestañas: Estadísticas (gráficas e indicadores con filtros combinables de cajero, categoría, tipo de producto y método de pago), Productos (búsqueda interactiva por nombre, código, categoría, tipo y estado de stock), Historial de ventas (consulta por periodo con resumen y acceso al ticket), Clientes (directorio con búsqueda por nombre). |
| Catálogos           | Módulo con dos pestañas. Proveedores: lista con nombre/razón social, RFC, teléfono, condiciones de pago y estado; filas expandibles con detalle de contacto y dirección; modal con cuatro subpestañas (General, Contacto, Dirección, Catálogo de productos). Clientes: lista con nombre, teléfono, correo y estado; modal de alta y edición; búsqueda y opción de mostrar inactivos. |
| Administración      | Usuarios, configuración del negocio, respaldos y bitácora de auditoría.                                                                         |
| Base de datos       | Pestaña Consola SQL (editor oscuro con snippets, Ctrl+Enter para ejecutar, resultados tabulares en dark mode, historial en localStorage). Pestaña Esquema (lista de tablas con métricas, expandible para ver columnas con colores por tipo de llave). Pestaña Triggers (lista con badges de evento/timing, definición expandible, crear y eliminar con confirmación). |
| Perfil de usuario   | Datos del usuario, cambio de contraseña y foto de perfil.                                                                                        |

### Flujo de una venta con descuento y pago mixto

1. El cajero inicia sesión.
2. Selecciona el módulo de ventas.
3. Opcionalmente selecciona un cliente registrado.
4. Busca productos por código o nombre y los agrega al carrito.
5. Por cada línea puede ingresar un descuento en porcentaje o monto fijo; el sistema calcula automáticamente el importe descontado.
6. El sistema valida existencias en tiempo real y calcula subtotal, descuentos, IVA y total.
7. El cajero selecciona el método de pago; si elige pago mixto, ingresa el monto por cada método (efectivo, tarjeta, transferencia).
8. El sistema valida que la suma de los pagos cubra el total.
9. Al confirmar, la venta se registra en una transacción: se inserta la venta, el detalle, los pagos y el movimiento de salida de inventario.
10. Se genera el ticket con folio, cajero, cliente, productos, totales y métodos de pago.
11. El cajero puede imprimir el ticket desde el modal o reimprimirlo posteriormente desde la pestaña Historial de ventas en Reportes.

### Flujo de administración de base de datos

1. El administrador navega al módulo Base de datos.
2. En la pestaña Consola SQL escribe o selecciona una sentencia SQL del historial o de los snippets predefinidos.
3. Presiona Ctrl+Enter o el botón Ejecutar.
4. El sistema ejecuta la sentencia, registra el evento en el log y muestra los resultados en una tabla dark-mode con número de filas y tiempo de ejecución.
5. En la pestaña Esquema puede explorar las tablas de la base de datos, consultar columnas con tipo, nulabilidad y llave para cada una, y copiar sentencias SELECT al portapapeles.
6. En la pestaña Triggers puede ver los triggers existentes con su timing, evento, tabla y definición completa. Puede crear un nuevo trigger ingresando su DDL o eliminar uno existente previa confirmación.

## Pruebas del sistema

El plan de pruebas valida que cada módulo cumpla sus requerimientos y que las operaciones críticas mantengan la consistencia de la base de datos. Las pruebas incluyen escenarios correctos, errores esperados y validaciones de seguridad.

| **ID** | **Prueba**                              | **Condición**                                             | **Resultado esperado**                                                                    |
|--------|-----------------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------|
| P-01   | Login válido                            | Usuario registrado con contraseña correcta                | El sistema permite el acceso y muestra el dashboard con indicadores.                      |
| P-02   | Login inválido                          | Contraseña incorrecta                                     | El sistema rechaza el acceso y muestra mensaje controlado.                                |
| P-03   | Alta de producto                        | Datos completos y código no repetido                      | Producto guardado correctamente con todos los campos.                                     |
| P-04   | Producto duplicado                      | Código ya existente                                       | El sistema impide guardar y muestra validación de duplicado.                              |
| P-05   | Venta con stock suficiente              | Producto con existencia disponible                        | Venta registrada, stock disminuye y movimiento de salida creado.                          |
| P-06   | Venta sin stock                         | Cantidad mayor a existencia                               | El sistema bloquea la venta con mensaje de existencia insuficiente.                       |
| P-07   | Descuento por porcentaje                | Se ingresa 10% de descuento en una línea de $100          | El sistema calcula $10 de descuento y muestra el subtotal de $90 en el ticket.           |
| P-08   | Descuento por monto fijo                | Se ingresa $15 de descuento en una línea                  | El ticket muestra exactamente $15 de descuento y el subtotal correcto.                   |
| P-09   | Ticket de venta generado               | Venta completada exitosamente                             | El ticket aparece automáticamente con folio, cajero, productos, total y método de pago.  |
| P-10   | Pago mixto válido                       | Efectivo $100 + Tarjeta $200 en venta de $300             | La venta se registra con dos filas en la tabla pago; el ticket muestra ambos métodos.   |
| P-11   | Pago mixto insuficiente                 | Suma de pagos < total de la venta                         | El sistema no permite registrar la venta hasta que los pagos cubran el total.            |
| P-12   | Reimpresión de ticket desde historial   | Administrador consulta una venta anterior                 | El ticket se recupera correctamente con todos sus datos originales.                       |
| P-13   | Filtros de reportes — método de pago    | Filtro "Transferencia" activo en Estadísticas             | Todos los paneles (ingresos, cajeros, categorías, productos) muestran solo ventas con transferencia. |
| P-14   | Filtros de reportes — categoría         | Filtro "Útiles escolares" activo                          | Los ingresos, productos más vendidos y categorías se restringen a esa categoría.         |
| P-15   | Búsqueda de productos en reportes       | Se escribe "libreta" en la pestaña Productos              | Solo aparecen productos cuyo nombre contiene "libreta" con precio y stock.               |
| P-16   | Filtro de stock bajo en reportes        | Filtro "Stock bajo" en la pestaña Productos               | Solo se muestran productos cuyo stock actual está entre 1 y el mínimo configurado.       |
| P-17   | Historial de ventas por fecha           | Se selecciona "Hoy" en la pestaña Historial               | Se muestra la lista de ventas del día con resumen de total y ticket promedio.            |
| P-18   | Compra a proveedor                      | Compra con productos válidos                              | Compra registrada, stock aumenta y movimiento de entrada creado.                         |
| P-19   | Orden de compra con folio               | Se crea una OC con folio "OC-2026-001"                    | La orden se guarda con ese folio; intentar crear otra con el mismo folio falla con mensaje de duplicado. |
| P-20   | Ajuste de inventario                    | Motivo y cantidad capturados                              | Movimiento de ajuste guardado y stock actualizado correctamente.                         |
| P-21   | Consola SQL — SELECT                    | Sentencia SELECT válida ejecutada por administrador        | El sistema muestra los resultados en tabla con columnas, filas, conteo y tiempo de ejecución. |
| P-22   | Consola SQL — acceso restringido        | Usuario cajero intenta acceder al módulo Base de datos     | El módulo no aparece en el menú del cajero; la ruta está protegida.                      |
| P-23   | Creación de trigger                     | DDL válido de CREATE TRIGGER ejecutado                    | El trigger aparece en la lista de la pestaña Triggers con timing, evento y tabla correctos. |
| P-24   | Eliminación de trigger                  | Administrador elimina un trigger existente                | El trigger desaparece de la lista después de confirmación; se registra en el log.        |
| P-25   | Explorador de esquema                   | Administrador expande una tabla en la pestaña Esquema     | Se muestran todas las columnas con tipo, nulabilidad, llave y valor por defecto.         |
| P-26   | Respaldo                                | Administrador ejecuta respaldo                            | Se genera archivo de respaldo y se registra el evento con fecha y ubicación.             |
| P-27   | Permisos de roles                       | Usuario cajero intenta acceder al módulo Administración   | El acceso es denegado; el sistema muestra el menú limitado al rol cajero.                |
| P-28   | Transacción fallida                     | Error simulado al guardar el detalle de una venta         | La venta se revierte completamente; el inventario no se descuenta.                       |
| P-29   | Alta de proveedor con RFC               | Se crea un proveedor con RFC "XAXX010101000" y contacto  | El proveedor se guarda correctamente; la lista muestra nombre, RFC y condiciones de pago. |
| P-30   | RFC con formato inválido                | Se intenta guardar un proveedor con RFC "123ABC"          | El sistema muestra validación de formato RFC antes de permitir guardar.                  |
| P-31   | Catálogo de productos del proveedor     | Se agrega un producto al catálogo de un proveedor         | El producto aparece en la lista de catálogo con código del proveedor y precio de lista.  |
| P-32   | Filtrado de productos en nueva orden    | Se selecciona un proveedor con catálogo al crear una OC   | El selector de productos muestra solo los productos del catálogo de ese proveedor.       |
| P-33   | Fila expandible de proveedor            | Se hace clic en la fila de un proveedor en Catálogos      | Se expande mostrando datos de contacto y dirección sin abrir modal adicional.            |
| P-34   | Búsqueda de proveedor por razón social  | Se escribe parte de la razón social en el buscador        | La lista filtra en tiempo real mostrando solo los proveedores que coinciden.             |
| P-35   | Alta y edición de cliente desde Catálogos | Se registra un cliente nuevo con nombre y teléfono      | El cliente aparece en la lista de la pestaña Clientes con estado Activo.                 |

### Criterios de aceptación

- El sistema registra productos, ventas y compras sin pérdida de información.
- El inventario se actualiza automáticamente al vender, comprar, ajustar o cancelar operaciones.
- Los usuarios tienen acceso únicamente a las funciones de su rol.
- Las consultas y reportes muestran información consistente con la base de datos, con filtros que afectan todos los paneles.
- Los tickets se generan correctamente al completar cada venta y pueden reimprimirse desde el historial.
- La consola SQL ejecuta sentencias y muestra resultados sin exponer el acceso a usuarios no administradores.
- El sistema cuenta con script SQL, seed de datos, documentación y ejecutable funcional.

## Administración de la base de datos

### Seguridad

- Crear usuarios de base de datos con permisos mínimos necesarios para la aplicación.
- No utilizar el usuario root de MySQL desde la aplicación.
- Almacenar credenciales de la aplicación en archivo de configuración protegido o variables de entorno.
- Usar hash seguro (bcrypt) para contraseñas de usuarios del sistema.
- Restringir operaciones administrativas, consultas directas y gestión de triggers a usuarios con rol de administrador.
- Registrar en bitácora toda sentencia SQL ejecutada desde la consola de administración, incluyendo usuario y hora.

### Triggers implementados en el sistema

Los triggers permiten automatizar reglas de negocio directamente en la base de datos, garantizando integridad incluso cuando operaciones se realizan fuera de la aplicación. El módulo de Administración de Base de Datos permite al administrador crear, visualizar y eliminar triggers sin necesidad de una herramienta externa.

| **Nombre sugerido**          | **Tabla**   | **Timing / Evento** | **Propósito**                                                            |
|------------------------------|-------------|---------------------|--------------------------------------------------------------------------|
| trg_venta_stock_update       | detalle_venta | AFTER INSERT      | Decrementar automáticamente el stock del producto al registrar una venta. |
| trg_compra_stock_update      | detalle_compra | AFTER INSERT     | Incrementar el stock del producto al registrar una compra.               |
| trg_cancelacion_stock_reverse| venta       | AFTER UPDATE       | Revertir el stock al cancelar una venta (cuando estado cambia a CANCELADA). |
| trg_log_precio_cambio        | producto    | BEFORE UPDATE      | Registrar en bitácora cuando el precio de venta de un producto cambia.   |

### Respaldos y restauración

Se recomienda generar respaldos diarios al cierre de operaciones y respaldos adicionales antes de cambios importantes en la base de datos. Los respaldos deben almacenarse en una ubicación distinta al equipo principal y conservarse por periodos definidos por el negocio. El módulo de Administración de la aplicación permite generar respaldos desde la interfaz sin necesidad de acceder al servidor directamente.

### Índices implementados

Para mejorar búsquedas y reportes se implementaron índices en las columnas más consultadas. Los índices se evalúan conforme crece la base de datos para evitar sobrecarga innecesaria en operaciones de escritura.

| **Tabla**               | **Campo**          | **Propósito**                                          |
|-------------------------|--------------------|--------------------------------------------------------|
| producto                | codigo             | Búsqueda rápida por código o código de barras.         |
| producto                | nombre             | Búsqueda por nombre en ventas y reportes.              |
| venta                   | fecha              | Reportes por periodo y consultas del historial.        |
| compra                  | fecha              | Consultas de compras por periodo.                      |
| movimiento_inventario   | fecha              | Auditoría y trazabilidad de inventario.                |
| detalle_venta           | id_producto        | Reporte de productos más vendidos.                     |
| orden_compra            | folio              | Búsqueda de órdenes por folio único.                   |
| proveedor_producto      | id_proveedor       | Consulta del catálogo de un proveedor específico.      |
| proveedor_producto      | id_producto        | Consulta de proveedores que ofrecen un producto.       |

## Resultados obtenidos

El sistema SIPAP fue desarrollado e implementado de forma completa, cubriendo todos los módulos planificados y añadiendo mejoras significativas que elevan su utilidad para un entorno real de papelería.

**Módulo de Ventas mejorado:** Panel dual con carrito de productos, descuento por línea con toggle entre porcentaje y monto fijo, selección de cliente, pago mixto con desglose por método, generación automática de ticket y panel de ventas del día en tiempo real.

**Módulo de Reportes ampliado:** Cuatro pestañas orientadas a usuarios de negocio. La pestaña Estadísticas mantiene las gráficas e indicadores, con filtros realmente funcionales que afectan coherentemente todos los paneles mediante JOINs dinámicos en el repositorio de reportes. La pestaña Productos permite buscar el catálogo completo por nombre, código, categoría, tipo y estado de stock. La pestaña Historial de ventas permite consultar ventas por periodo, ver resúmenes y reimprimir tickets. La pestaña Clientes provee un directorio con búsqueda por nombre.

**Módulo de Base de Datos:** Herramienta de administración directa para el rol administrador. Consola SQL con historial persistente, snippets de consultas comunes, ejecución de cualquier sentencia SQL y resultados en tabla dark-mode. Explorador de esquema de tablas con columnas detalladas. Gestión completa de triggers con visualización de definición, creación mediante DDL y eliminación con confirmación.

**Proveedores enriquecidos:** Campos fiscales (RFC, razón social, condiciones de pago), contacto comercial dedicado, dirección completa y catálogo de productos por proveedor con código y precio propios.

**Órdenes de compra:** Ciclo completo con folio único personalizable, flujo de aprobación y recepción con control de cantidades.

- Modelo relacional implementado y probado para una papelería real.
- Requerimientos funcionales y no funcionales cumplidos y validados.
- Diseño modular para aplicación de escritorio con separación clara de capas.
- Scripts SQL de esquema y datos semilla listos para despliegue.
- Plan de pruebas ejecutado con criterios de aceptación cumplidos.
- Propuesta e implementación de respaldo, seguridad, triggers y mantenimiento de datos.

## Conclusiones

El desarrollo del sistema SIPAP demostró que es posible construir una aplicación de escritorio completa y funcional para la gestión de una papelería utilizando MySQL, Electron, TypeScript y React. La solución cubre desde el registro de ventas con ticket hasta la administración directa de la base de datos, pasando por reportes con filtros reales, gestión de órdenes de compra y un catálogo enriquecido de proveedores.

Desde el enfoque de Administración de Bases de Datos, el proyecto evidencia la importancia de diseñar correctamente las tablas, relaciones, restricciones, transacciones, índices y triggers antes y durante la construcción de la aplicación. Una base de datos bien administrada garantiza integridad, seguridad, trazabilidad y disponibilidad de la información, lo que se traduce en una aplicación confiable y mantenible.

El módulo de Administración de Base de Datos incorporado en la aplicación elimina la necesidad de herramientas externas para las operaciones más comunes de un administrador: ejecutar consultas de diagnóstico, explorar el esquema de tablas y gestionar triggers. Esto permite que el negocio sea autónomo en el mantenimiento de su información.

Los reportes con filtros coherentes resuelven una necesidad real del negocio: poder segmentar la información por cajero, categoría, tipo de producto o método de pago y obtener una visión unificada de todos los indicadores bajo el mismo filtro. Esto apoya la toma de decisiones informadas por parte del dueño o administrador.

El sistema queda preparado para crecer en versiones futuras mediante funcionalidades como facturación electrónica CFDI, lector de código de barras integrado, multi-sucursal, sincronización en la nube o integración con servicios externos de impresión y terminales bancarias.

## Bibliografía

Electron. (s. f.). Electron documentation. https://www.electronjs.org/docs/latest/

Meta Open Source. (s. f.). React documentation. https://react.dev/

Microsoft. (s. f.). TypeScript documentation. https://www.typescriptlang.org/docs/

Oracle. (s. f.). MySQL 8.4 Reference Manual. https://dev.mysql.com/doc/

Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner's approach* (9th ed.). McGraw-Hill.

Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.

Silberschatz, A., Korth, H. F., & Sudarshan, S. (2020). *Database system concepts* (7th ed.). McGraw-Hill.

## Anexos

### Anexo A. Descripción de archivos SQL del proyecto

| **Archivo**             | **Propósito**                                                                                                     |
|-------------------------|-------------------------------------------------------------------------------------------------------------------|
| `database/schema.sql`   | DDL completo: creación de la base de datos, todas las tablas, relaciones, restricciones e índices.               |
| `database/seed_data.sql`| Datos iniciales: roles, usuarios, categorías, productos, clientes, proveedores y ventas base para pruebas.       |
| `database/seed_data_v2.sql` | Datos suplementarios: más ventas históricas, compras adicionales de junio y ajustes de stock bajo.          |

### Anexo B. Historias de usuario

| **ID** | **Historia de usuario**                                                                                                                     |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| HU-01  | Como administrador, quiero registrar productos para mantener actualizado el catálogo de la papelería.                                       |
| HU-02  | Como cajero, quiero buscar productos rápidamente por nombre o código para agilizar la atención al cliente.                                  |
| HU-03  | Como cajero, quiero registrar una venta para descontar inventario automáticamente y generar el ticket del cliente.                          |
| HU-04  | Como cajero, quiero aplicar un descuento en porcentaje o monto fijo por cada producto para flexibilizar la atención al cliente.             |
| HU-05  | Como cajero, quiero que el ticket se genere automáticamente al completar la venta para entregarlo al cliente o imprimirlo de inmediato.     |
| HU-06  | Como cajero, quiero registrar un pago mixto indicando cuánto se paga con efectivo y cuánto con tarjeta para dejar el registro correcto.     |
| HU-07  | Como encargado de inventario, quiero ver productos con stock bajo para solicitar reposición oportunamente.                                  |
| HU-08  | Como encargado de inventario, quiero gestionar órdenes de compra con folio para llevar un control formal de las solicitudes a proveedores.  |
| HU-09  | Como administrador, quiero registrar compras para aumentar existencias y conservar historial con el proveedor correspondiente.              |
| HU-10  | Como administrador, quiero consultar el historial de ventas por fecha y reimprimir tickets para resolver dudas o reclamaciones de clientes. |
| HU-11  | Como administrador, quiero filtrar los reportes por cajero, categoría, tipo de producto y método de pago para analizar el desempeño.       |
| HU-12  | Como administrador o cajero, quiero buscar productos y servicios desde Reportes para consultar precios y stock sin cambiar de módulo.       |
| HU-13  | Como administrador, quiero ejecutar consultas SQL desde la aplicación para administrar la base de datos sin herramientas externas.          |
| HU-14  | Como administrador, quiero crear y gestionar triggers para automatizar reglas de negocio directamente en la base de datos.                  |
| HU-15  | Como administrador, quiero ver el esquema de las tablas de la base de datos para entender la estructura sin usar la terminal de MySQL.      |
| HU-16  | Como administrador, quiero registrar datos fiscales y de contacto de los proveedores para tener información completa para futuras compras.  |
| HU-17  | Como administrador, quiero generar respaldos de la base de datos para proteger la información del negocio ante fallas o pérdida de datos.   |
| HU-18  | Como administrador, quiero registrar los datos fiscales y de contacto de mis proveedores desde una pantalla dedicada para tener toda la información del negocio centralizada. |
| HU-19  | Como administrador, quiero ver los datos de contacto del proveedor directamente en la lista sin abrir un formulario para consultarlos rápidamente. |
| HU-20  | Como administrador, quiero gestionar el catálogo de productos de cada proveedor desde la misma pantalla del proveedor para saber qué me ofrece cada uno y a qué precio. |
| HU-21  | Como cajero, quiero registrar nuevos clientes desde el módulo de Catálogos para mantener el directorio actualizado sin interrumpir el proceso de venta. |

### Anexo C. Guion sugerido para video demostrativo

| **Bloque** | **Contenido**                                              | **Duración sugerida** |
|------------|------------------------------------------------------------|-----------------------|
| 1          | Presentación del equipo y tema                             | 30 segundos           |
| 2          | Explicación de la problemática                             | 1 minuto              |
| 3          | Descripción de la solución y tecnologías                   | 1.5 minutos           |
| 4          | Demostración de login y dashboard                          | 1 minuto              |
| 5          | Demostración de productos e inventario con stock bajo      | 2 minutos             |
| 6          | Demostración de venta con descuento, pago mixto y ticket   | 2 minutos             |
| 7          | Demostración de reportes con filtros y búsqueda            | 2 minutos             |
| 8          | Demostración de base de datos: consola SQL y triggers      | 1.5 minutos           |
| 9          | Respaldos, órdenes de compra y administración              | 1 minuto              |
| 10         | Participación de integrantes y cierre                      | 30 segundos           |

### Anexo D. Estructura sugerida para presentación ejecutiva

| **Diapositiva** | **Contenido**                                                                             |
|-----------------|-------------------------------------------------------------------------------------------|
| 1               | Portada: nombre del proyecto, tema, integrantes y roles.                                  |
| 2               | Problemática identificada en la papelería.                                                |
| 3               | Propuesta de solución y alcance implementado.                                             |
| 4               | Objetivos y funcionalidades cumplidas.                                                    |
| 5               | Tecnologías utilizadas: MySQL, Electron, TypeScript y React.                              |
| 6               | Arquitectura y módulos del sistema.                                                       |
| 7               | Modelo de base de datos: entidades, relaciones y triggers.                                |
| 8               | Módulo de Ventas: carrito, descuento por línea, pago mixto y ticket.                     |
| 9               | Módulo de Reportes: estadísticas con filtros reales, búsqueda, historial y clientes.     |
| 10              | Módulo de Base de Datos: consola SQL, esquema de tablas y gestión de triggers.           |
| 11              | Resultados obtenidos, pruebas y criterios de aceptación.                                  |
| 12              | Conclusiones y trabajo futuro.                                                            |
