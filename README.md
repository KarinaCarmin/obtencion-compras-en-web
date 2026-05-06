# 🤖 Bot RPA – Obtención de Compras (Panamá Compra)

Bot desarrollado en **Blue Prism v7.5** que automatiza la extracción de información de compras públicas desde el portal **Panamá Compra**, consolida los datos en un reporte Excel y notifica por correo electrónico.

## 📋 Descripción del proceso

El bot accede al portal de compras públicas de Panamá, realiza búsquedas avanzadas con criterios configurables, extrae los resultados paginados (fecha, monto, enlaces), genera un reporte consolidado y lo distribuye por email de forma automática.

## 🧩 Componentes de la Release

### Proceso principal
| Proceso | Subhojas |
|---|---|
| `Obtencion Compras` | Launch App, Search Purchases, Get Table Data, Generate Report, Update Report, Open Report, Search Data, Launch Links, Buscar email |

### Objetos de negocio (VBOs)
| Objeto | Función |
|---|---|
| `Panama Compra - Busqueda Avanzada` | Búsqueda paginada, extracción de resultados, fecha y monto |
| `Panama Compra - Generales` | Launch, navegación, manejo de pop-ups y cierre |
| `MS Excel VBO` | Creación, lectura y escritura del reporte Excel |
| `MS Outlook Email VBO` | Envío del reporte por correo |
| `Utility - Collection Manipulation` | Filtrado, merge y transformación de datos |
| `Utility - Date and Time Manipulation` | Formateo y cálculo de fechas |
| `Utility - Environment` | Gestión del entorno y procesos del sistema |
| `Utility - General` | Funciones auxiliares generales |

## 🔧 Stack técnico

- **Herramienta RPA:** Blue Prism 7.5.1
- **Aplicación automatizada:** Portal web Panamá Compra
- **Integración:** Microsoft Excel · Microsoft Outlook
- **Tipo de automatización:** Unattended

## 🗂️ Estructura del grupo de objetos

```
📁 Panama_Compra
   ├── Panama Compra - Generales
   └── Panama Compra - Busqueda Avanzada
📁 Default
   ├── Obtencion Compras (proceso principal)
   └── VBOs utilitarios
```

## ▶️ Flujo de ejecución

```
Inicio
  └── Launch App           → Abre el portal Panamá Compra
  └── Search Purchases     → Ejecuta búsqueda avanzada con filtros
  └── Get Table Data       → Extrae resultados por página (paginación automática)
  └── Generate Report      → Crea el archivo Excel con los datos
  └── Update Report        → Completa y formatea el reporte
  └── Buscar email         → Identifica destinatarios
  └── Envío por Outlook    → Distribuye el reporte final
Fin
```

## 📦 Instalación

1. Importar el archivo `Release_panama_Compras_v1.bprelease` en Blue Prism
2. Verificar que los VBOs de MS Excel y MS Outlook estén correctamente configurados
3. Validar las credenciales y URL del portal Panamá Compra en el environment
4. Ejecutar el proceso `Obtencion Compras` desde la consola de Blue Prism