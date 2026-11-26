# 📋 PRD — Don Queso

> **PRD** (*Product Requirements Document*): la **carta del restaurante** del proyecto. Dice **qué** construimos, **para quién** y **cómo sabremos que quedó bien**.

![Versión](https://img.shields.io/badge/versión-1.0-B42318?style=for-the-badge)
![Estado](https://img.shields.io/badge/estado-aprobado-3F7D3A?style=for-the-badge)
![Fecha](https://img.shields.io/badge/fecha-2026--11--24-1C1917?style=for-the-badge)
![Moneda](https://img.shields.io/badge/moneda-Bs-F2B705?style=for-the-badge)

> [!NOTE]
> Lo marcado con *(sugerido)* es una propuesta: se puede cambiar.

---

## 1. Resumen

Don Queso recibe pedidos solo por teléfono y WhatsApp, lo que causa errores de precio y pedidos perdidos. El sitio permite **elegir o armar una pizza, pedirla en menos de 2 minutos** y que el dueño vea cada pedido ordenado en su panel.

## 2. El negocio

| Dato | Valor |
|---|---|
| Nombre | **Don Queso** |
| Dirección | Av. Hernando Siles 1000, Sucre, Bolivia |
| Moneda | Bolivianos (**Bs**) |
| Horario | Martes a domingo, 18:00 a 23:00 *(sugerido)* |
| WhatsApp | +591 70000000 *(pendiente: número real)* |
| Entrega | Recojo en el local o delivery en Sucre (Bs 10) *(sugerido)* |
| Pago | Al recibir: efectivo o QR *(sugerido)* |
| Historia | Giuseppe y Lucía llegaron de Nápoles en 1998, se enamoraron de Sucre y se quedaron. Unieron la receta napolitana con ingredientes bolivianos *(sugerido)* |

## 3. Usuarios

| Cliente | Administrador |
|---|---|
| Vecinos y estudiantes de Sucre, de 18 a 40 años, que piden desde el celular | El dueño, desde su celular o computadora |
| Quiere saber el **precio exacto** antes de pedir | Quiere ver los **pedidos nuevos** y cambiar su estado |
| Le preocupa que el pedido llegue mal o tarde | Quiere actualizar precios y fotos **sin tocar código** |
| *"Es viernes, somos 4: pedimos una familiar Don Queso y una mediana armada a mi gusto."* | *"Se acabó el choclo: lo marco como agotado y sigo atendiendo."* |

## 4. Objetivos y métricas

| Objetivo | Cómo se mide |
|---|---|
| Pedir rápido | Un pedido completo en **menos de 2 minutos** |
| Precios sin errores | El total siempre lo calcula el servidor (prueba de seguridad aprobada) |
| Sitio rápido en celular | Lighthouse **90 o más** en las 4 notas |
| Dueño autónomo | Cambia un precio en **menos de 1 minuto**, sin ayuda |

## 5. Alcance

| ✅ Incluye | ❌ Fuera de alcance (versión 1) |
|---|---|
| Inicio, menú, armador de pizzas, carrito, pedido y confirmación | Pagos en línea |
| Tema claro y oscuro | Cuentas de clientes |
| Panel: pedidos, pizzas, ingredientes y configuración | Seguimiento del pedido en vivo |
| | Cupones y varios idiomas |

## 6. El menú

### Tamaños

| Tamaño | Diámetro | Para |
|---|---|---|
| Personal | 25 cm | 1 persona |
| Mediana | 30 cm | 2 a 3 personas |
| Familiar | 40 cm | 4 a 5 personas |

### Pizzas *(precios sugeridos, en Bs)*

| Pizza | Descripción corta | Personal | Mediana | Familiar |
|---|---|---:|---:|---:|
| Margarita | Tomate, mozzarella y albahaca fresca | 35 | 55 | 80 |
| Pepperoni | Doble pepperoni y mozzarella | 40 | 62 | 90 |
| Hawaiana | Jamón, piña y mozzarella | 40 | 62 | 90 |
| Vegetariana | Pimentón rojo y verde, champiñones y tomate | 40 | 62 | 90 |
| **Chuquisaqueña** | Chorizo chuquisaqueño, choclo y locoto: sabor de Sucre | 45 | 70 | 100 |
| **Don Queso** | La de la casa: cuatro quesos | 45 | 70 | 100 |
| **Arma tu pizza** | Base de salsa y mozzarella + tus ingredientes | 30 | 48 | 70 |

### Ingredientes para armar

Hasta **4 por pizza**. El precio es el mismo en cualquier tamaño *(sugerido)*:

| Precio | Ingredientes |
|---|---|
| **Bs 3** | `albahaca` · `pimentón rojo` · `pimentón verde` · `locoto` |
| **Bs 5** | `pepperoni` · `jamón` · `tocino` · `champiñones` · `piña` · `choclo` |

## 7. Historias de usuario

Formato: *Como … quiero … para …* + **criterios de aceptación (CA)** comprobables.

### Sitio público

**H1.** Como cliente quiero ver el menú con fotos y precios para decidir rápido.
- [ ] CA1: `/menu` muestra las 7 opciones (6 pizzas + "Arma tu pizza") con foto, descripción y precio "desde Bs X".
- [ ] CA2: Al elegir una pizza, puedo cambiar el tamaño y el precio se actualiza.

**H2.** Como cliente quiero una portada atractiva para confiar en el local.
- [ ] CA1: El inicio tiene portada, pizzas del menú, "Arma tu pizza", cómo pedir, nosotros y ubicación.
- [ ] CA2: Animación de entrada suave; se desactiva si el celular pide "reducir movimiento".
- [ ] CA3: Puedo cambiar entre tema claro y oscuro, y el sitio recuerda mi elección.

### Armador de pizzas

**H3.** Como cliente quiero armar mi pizza y verla mientras la armo.
- [ ] CA1: En `/arma-tu-pizza` elijo tamaño y hasta 4 ingredientes; cada uno aparece sobre la pizza.
- [ ] CA2: Al llegar a 4, los demás se desactivan con el aviso "Máximo 4 ingredientes".
- [ ] CA3: El precio se muestra en vivo (base del tamaño + el precio de cada ingrediente: Bs 3 o Bs 5).

### Pedido

**H4.** Como cliente quiero juntar varias pizzas en un solo pedido.
- [ ] CA1: Un carrito guarda las pizzas aunque recargue la página.
- [ ] CA2: Puedo cambiar cantidades (1 a 10) y quitar pizzas.

**H5.** Como cliente quiero enviar mi pedido con mis datos.
- [ ] CA1: En `/pedido` dejo nombre, celular (8 dígitos), recojo o delivery (con dirección), forma de pago y una nota opcional.
- [ ] CA2: Al enviar veo `/pedido/listo` con mi número de pedido (ej. **DQ-0042**) y un botón para avisar por WhatsApp.
- [ ] CA3: **El total lo calcula el servidor.** Si alguien cambia el precio desde las herramientas del navegador, el pedido se guarda con el precio correcto.
- [ ] CA4: Si el local no está aceptando pedidos, el sitio lo avisa y no deja enviar.

### Panel de administración (`/admin`)

**H6.** Como dueño quiero entrar con mi correo y contraseña para que nadie más cambie nada.
- [ ] CA1: Sin sesión de administrador, cualquier página de `/admin` lleva al login.

**H7.** Como dueño quiero ver los pedidos nuevos y cambiar su estado.
- [ ] CA1: `/admin/pedidos` lista los pedidos **en curso** (Nuevo, En preparación, Listo), los nuevos primero, con su **fecha y hora**, y se actualiza sola cada 30 segundos.
- [ ] CA4: Las listas se dividen en páginas de 20 pedidos con un paginador (Anterior · Página X de Y · Siguiente).
- [ ] CA5: Al pasar un pedido a **Entregado** o **Cancelado**, sale de "En curso" y va al **Historial** (`/admin/pedidos/historial`), que tiene los filtros Entregados y Cancelados.
- [ ] CA2: Estados: **Nuevo** → **En preparación** → **Listo** → **Entregado** (o **Cancelado**).
- [ ] CA3: Veo el detalle: pizzas, ingredientes, datos del cliente y total.

**H8.** Como dueño quiero editar pizzas e ingredientes.
- [ ] CA1: Cambio nombre, descripción, precios por tamaño, foto y si se muestra o no.
- [ ] CA2: Puedo marcar un ingrediente como "agotado" y desaparece del armador.

**H9.** Como dueño quiero editar los datos del negocio.
- [ ] CA1: En `/admin/configuracion` cambio WhatsApp, horario, costo de delivery y redes sociales.
- [ ] CA2: Un interruptor "Aceptando pedidos" pausa los pedidos al instante.

## 8. Flujo del cliente

```mermaid
flowchart LR
    A["Inicio"] --> B{"¿Qué quiere?"}
    B -->|"Ver menú"| C["Elige pizza<br/>y tamaño"]
    B -->|"Arma tu pizza"| D["Tamaño +<br/>hasta 4 ingredientes"]
    C --> E["Carrito"]
    D --> E
    E --> F["Sus datos"]
    F --> G["✅ Pedido DQ-0042"]
    G --> H["Aparece en /admin"]
```

En la confirmación, un botón abre WhatsApp con este mensaje ya escrito:

> Hola Don Queso, acabo de hacer el pedido **DQ-0042** desde la web.

## 9. Requisitos generales

| Requisito |
|---|
| **Celular primero**, botones de al menos 44 px, contraste AA en ambos temas |
| **Rápido:** fotos en WebP con el tamaño justo |
| **Seguro:** el público solo lee el menú y crea pedidos a través del servidor; solo el admin ve y cambia datos |
| **SEO local:** título y descripción con "pizzería en Sucre" |

## 10. Supuestos y riesgos

| Riesgo | Qué hacemos |
|---|---|
| No hay fotos reales todavía | Se usan imágenes generadas, fotos libres o dibujos (ver `ESTILO.md`) y se reemplazan después |
| Pedidos falsos | Máximo 10 pizzas por pedido, celular validado y un campo trampa invisible para robots |
| El plan gratis de Supabase se pausa tras 7 días sin visitas | Se reactiva con un clic |

## 11. Pendientes

- [ ] Número real de WhatsApp y redes sociales.
- [ ] Confirmar horario, precios y costo de delivery.
