# Columba

Plantilla de carta con pedido y reserva por WhatsApp para restaurantes pequeños. Una sola página estática, sin backend, que se despliega gratis y se adapta a cada local cambiando un archivo de configuración.

| | |
|---|---|
| **Estado** | Arranque (diciembre 2026). La base es el rediseño de Shan Ghai; falta separar los datos del restaurante en un archivo de configuración. |
| **Relación con Grus** | Columba es la versión simple y sin backend. [Grus](https://github.com/miguelacaceresrios/Grus) es el sistema dedicado con base de datos, reglas en servidor y panel de cocina. |
| **Autor** | Miguel Angel Caceres Rios |

---

## 1. Qué es

Una página para restaurantes que no necesitan (todavía) un sistema completo:

- **Carta** en acordeón por categorías, con espacio para foto de cada plato.
- **Pedido** con carrito de solo texto (domicilio o recoger), que se envía como mensaje de WhatsApp.
- **Reserva** con día y hora según el horario real del local, personas y ocasión, también por WhatsApp.
- **Horario** compacto con estado "abierto ahora / cerrado ahora" en zona `America/Bogota`.

No guarda pedidos ni reservas: el mensaje de WhatsApp es el registro. Cuando el negocio quiera registrarlos, validarlos en servidor o ver los pedidos en una tablet, es el momento de pasar a Grus.

## 2. Qué se personaliza por restaurante

Todo debe vivir en un único bloque de configuración, sin tocar el resto del código:

| Dato | Ejemplo |
|---|---|
| Nombre y descripción | Nombre del local, una línea de presentación |
| WhatsApp | Número con indicativo de país, sin `+` ni espacios |
| Horario | Franjas por día de la semana, días cerrados, notas |
| Reglas de reserva | Último turno, anticipación, días visibles, máximo de personas |
| Formas de pago | Efectivo, transferencia, Nequi, etc. |
| Carta | Categorías, platos, descripción, precio y foto opcional |
| Imagen principal | Foto de la fachada |
| Colores | Rojo y tinta, hoy definidos como variables CSS |

**Decisión pendiente:** dónde vive la configuración.

| Opción | A favor | En contra |
|---|---|---|
| `config.json` aparte, leído con `fetch` | Limpio y fácil de duplicar por cliente | No funciona abriendo el HTML con doble clic; requiere servidor estático |
| Bloque `<script>` dentro del `index.html` | Abre directo desde el disco, un solo archivo | Para cambiar datos se edita el HTML |

## 3. Reglas que implementa la plantilla

- **Cerrado no se vende:** fuera de horario el botón de pedir queda deshabilitado con el aviso de cuándo abre. Como no hay backend, esta regla solo vive en el navegador; para forzarla en servidor hace falta Grus.
- **Reservas:** solo se ofrecen turnos dentro del horario, desde la anticipación mínima y hasta el último turno antes del cierre.
- **Hora de referencia:** `America/Bogota`.

## 4. Despliegue

Es un sitio estático: sirve cualquier hosting gratuito (Cloudflare Pages, GitHub Pages, Netlify). Para publicar, la carpeta debe tener `index.html` y la imagen principal en la raíz.

## 5. Estructura actual

```
columba/
├── index.html         # página completa (CSS y JS dentro)
├── fachada-crop.jpg   # imagen principal usada por la página
└── README.md
```

Hoy `index.html` es el rediseño de Shan Ghai tal cual. El primer paso de la hoja de ruta es volverlo genérico.

## 6. Hoja de ruta

- [ ] **1. Separar la configuración** del restaurante (decisión de la sección 2).
- [ ] **2. Quitar todo dato de Shan Ghai del código,** dejando un ejemplo ficticio.
- [ ] **3. Probar con un segundo restaurante** cambiando solo la configuración.
- [ ] **4. Documentar** cómo duplicar la plantilla y desplegarla.
- [ ] **5. Ofrecer el puente a Grus** cuando un cliente necesite registro de pedidos.

## 7. Pendientes

- Número real de WhatsApp: hoy es el valor de ejemplo `57XXXXXXXXXX` y los pedidos no llegan a nadie hasta cambiarlo.
- Los platos de Sushi Bar, Wok, Ramen y Mariscos son de ejemplo; solo las bebidas son la carta real de Shan Ghai.
- Reglas de reserva (60 min de último turno, 60 min de anticipación, 14 días, 12 personas) sin confirmar con el restaurante.
- Fotos reales de los platos.

## 8. Privacidad

El repositorio no contiene datos de clientes. El número de WhatsApp de cada restaurante es de su propiedad y se configura por local.
