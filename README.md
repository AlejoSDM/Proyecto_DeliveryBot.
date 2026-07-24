# ☕ DeliveryBot – Gestión de Pedidos Internos de Cafetería

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automatización-orange?style=for-the-badge&logo=n8n" />
  <img src="https://img.shields.io/badge/Telegram-Bot-blue?style=for-the-badge&logo=telegram" />
  <img src="https://img.shields.io/badge/Google%20Sheets-Base%20de%20Datos-green?style=for-the-badge&logo=googlesheets" />
</p>

# Google Sheets
---
https://docs.google.com/spreadsheets/d/1t3iR-bgXanMnsBBg1vWD0WhVUew2Nbmfr0RTPaz9OxY/edit?usp=sharing

# 📌 Descripción

**DeliveryBot** es un sistema automatizado desarrollado con **n8n** que permite gestionar pedidos internos de cafetería mediante un bot de **Telegram**.

La solución está diseñada para instituciones como universidades, oficinas y empresas donde los usuarios pueden realizar pedidos desde su teléfono, consultar el menú disponible, hacer seguimiento de su orden y recibir notificaciones automáticas durante todo el proceso.

Toda la información del sistema se almacena en **Google Sheets**, facilitando la administración del menú, el inventario y el historial de pedidos sin necesidad de una base de datos tradicional.

---

# 🚀 Problemática

En muchos entornos institucionales los pedidos de cafetería aún se realizan manualmente, generando problemas como:

- Largas filas durante los horarios de mayor demanda.
- Errores al tomar pedidos.
- Pérdida de órdenes.
- Mala organización en cocina.
- Desconocimiento del tiempo de entrega por parte del usuario.
- Dificultad para generar reportes de ventas.

DeliveryBot automatiza completamente este proceso mediante flujos inteligentes.

---

# 🎯 Objetivos

- Implementar un sistema digital de pedidos mediante Telegram.
- Automatizar el cálculo del valor total de cada compra.
- Generar números únicos para cada pedido.
- Gestionar automáticamente los estados de las órdenes.
- Centralizar el menú e inventario en Google Sheets.
- Generar reportes automáticos de ventas.
- Mejorar la comunicación entre cocina y cliente mediante notificaciones automáticas.

---

# 🏗 Arquitectura del Sistema

```
Usuario
   │
   ▼
Telegram Bot
   │
   ▼
n8n Workflow
   │
   ├────────► Google Sheets
   │             │
   │             ├── MENU
   │             ├── PEDIDOS
   │             ├── USUARIOS
   │             └── SESSIONS
   │
   ▼
Notificaciones automáticas
```

---

# 🛠 Tecnologías Utilizadas

- n8n
- Telegram Bot API
- Google Sheets
- Google Drive
- JavaScript (Code Node)
- JSON
- Webhooks

---

# 📂 Estructura del Proyecto

```
DeliveryBot/
│
├── README.md
├── workflow.json
├── assets/
│   ├── capturas/
│   └── diagramas/
└── docs/
```

---

# 📊 Modelo de Datos

## Hoja MENU

| Campo | Descripción |
|--------|-------------|
| id_producto | Identificador único |
| nombre | Nombre del producto |
| descripcion | Descripción |
| precio | Precio |
| categoria | Categoría |
| stock | Inventario disponible |

---

## Hoja PEDIDOS

| Campo | Descripción |
|--------|-------------|
| id_pedido | Identificador único |
| id_usuario | Usuario que realizó el pedido |
| detalles_pedido | Productos solicitados |
| total_pago | Valor total |
| estado | Estado actual |
| fecha | Fecha |
| hora | Hora |

---

## Hoja USUARIOS

| Campo | Descripción |
|--------|-------------|
| telegram_id | ID de Telegram |
| nombre_completo | Nombre del usuario |
| departamento | Área o dependencia |
| puntos_lealtad | Sistema de puntos |

---

## Hoja SESSIONS

| Campo | Descripción |
|--------|-------------|
| telegram_id | Usuario |
| pantalla_actual | Estado del menú |
| carrito_temporal | Productos seleccionados |
| ultimo_cambio | Última actualización |

---

# 🔄 Flujo General

1. El usuario inicia conversación con el bot.
2. El bot muestra el menú.
3. El usuario selecciona productos.
4. Se construye el carrito.
5. Se calcula el total.
6. Se confirma la compra.
7. Se valida el inventario.
8. Se genera el pedido.
9. Se actualiza el stock.
10. Se notifica a cocina.
11. El usuario recibe el seguimiento del pedido.

---

# 📌 Estados del Pedido

- 🟢 Recibido
- 🟡 En preparación
- 🟠 En camino
- 🔵 Entregado

Cada cambio de estado genera una notificación automática al usuario.

---

# 📸 Capturas del Proyecto

## Flujo Principal

![alt text](image.png)

---

## Flujo de la confirmacion del pedido

![alt text](image-1.png)

---

## Flujo de la cocina

![alt text](image-2.png)

---

## Flujo de reportes

![alt text](image-3.png)

---

## Google Sheets

![alt text](image-4.png)
---
![alt text](image-5.png)
---
![alt text](image-6.png)
---
![alt text](image-7.png)
---
![alt text](image-8.png)
---
![alt text](image-9.png)
---

# 📱 Funcionalidades

- Consulta del menú.
- Selección de productos.
- Carrito de compras.
- Confirmación del pedido.
- Cálculo automático del total.
- Generación automática del ID del pedido.
- Validación de inventario.
- Actualización automática del stock.
- Seguimiento del estado del pedido.
- Notificaciones automáticas.
- Registro de usuarios.
- Historial de pedidos.
- Reportes automáticos.

---

# 📈 Resultados Esperados

- Eliminación de pérdida de pedidos.
- Reducción aproximada del **40%** en los tiempos de espera.
- Mayor organización para el personal de cocina.
- Seguimiento en tiempo real por parte del usuario.
- Reportes automáticos para la administración.
- Mejor control del inventario.

---

# 📦 Instalación

1. Clonar el repositorio.

```bash
git clone https://github.com/usuario/Proyecto_DeliveryBot..git
```

2. Importar el archivo `workflow.json` en n8n.

3. Configurar las credenciales de:

- Telegram Bot
- Google Sheets

4. Crear las hojas:

- MENU
- PEDIDOS
- USUARIOS
- SESSIONS

5. Ejecutar el workflow.

---

# 📁 Entregables

- README.md
- Workflow JSON
- Google Sheets configurado
- Capturas de los flujos
- Repositorio en GitHub

---

# 👨‍💻 Autor

**Alejandro Solano Durán**

Proyecto desarrollado como evidencia de automatización de procesos utilizando **n8n**, **Telegram**, **Gmail** y **Google Sheets**.

