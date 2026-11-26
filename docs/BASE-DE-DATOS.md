# 🗄️ BASE DE DATOS — Qué guardamos y quién tiene la llave

> Supabase es **la bodega**. Este documento dice qué estantes hay (tablas), qué hay en cada uno y **quién puede abrir cada puerta** (RLS).

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![RLS](https://img.shields.io/badge/RLS-activado-3F7D3A?style=for-the-badge)

---

## 1. Tres ideas antes de empezar

| Idea | En simple |
|---|---|
| **RLS** (*Row Level Security*) | Reglas que viven **dentro** de Supabase y deciden quién lee o cambia cada fila. Aunque alguien tenga la llave pública, las reglas mandan |
| **Llave pública** (`SUPABASE_PUBLISHABLE_KEY`) | "La dirección de la bodega + un pase de visitante". Es pública por diseño, pero igual solo la usa el servidor |
| **Admin** | Un usuario de Supabase cuyo id está en la tabla `admins`. Tener sesión no basta: hay que estar en esa lista |

## 2. Tablas

```mermaid
erDiagram
    pizzas ||--o{ order_items : "aparece en"
    orders ||--|{ order_items : "contiene"
    pizzas {
        uuid id
        text name
        int price_small
        int price_medium
        int price_large
        bool is_custom
        bool is_visible
    }
    toppings {
        uuid id
        text name
        int price
        bool is_available
    }
    orders {
        uuid id
        text code
        text customer_name
        text phone
        text status
        int total
    }
    order_items {
        uuid id
        uuid order_id
        text size
        int quantity
        jsonb toppings
        int line_total
    }
    settings {
        text whatsapp
        int delivery_fee
        bool accepting_orders
    }
    admins {
        uuid user_id
    }
```

### Quién puede hacer qué

| Tabla | Qué guarda | Público (sin sesión) | Admin |
|---|---|---|---|
| `settings` | Una sola fila: WhatsApp, horario, delivery, redes, `accepting_orders` | ✅ Lee | ✅ Lee y edita |
| `pizzas` | Las 7 opciones del menú | ✅ Solo las visibles | ✅ Todo |
| `toppings` | Ingredientes del armador | ✅ Solo los disponibles | ✅ Todo |
| `orders` | Pedidos (datos del cliente y totales) | ❌ Nada | ✅ Lee y cambia el estado |
| `order_items` | Pizzas de cada pedido | ❌ Nada | ✅ Lee |
| `admins` | Quién es administrador | ❌ Nada | ✅ Solo su propia fila |

### Columnas completas

<details>
<summary><b>Ver todas las columnas</b> (clic para abrir)</summary>

- **`pizzas`**: `id`, `slug`, `name`, `description`, `image_url`, `price_small`, `price_medium`, `price_large`, `is_custom` (true solo para "Arma tu pizza"), `is_visible`, `sort_order`, `badge` (insignia opcional: "La de la casa", "Vegetariana", "Sabor de Sucre").
- **`toppings`**: `id`, `slug`, `name`, `price`, `image_url` (unidad del ingrediente), `is_available`, `sort_order`.
- **`orders`**: `id`, `code` (DQ-0001…), `customer_name`, `phone`, `delivery_type` (`pickup` | `delivery`), `address`, `notes`, `payment_method` (`cash` | `qr`), `subtotal`, `delivery_fee`, `total`, `status` (`new` | `preparing` | `ready` | `delivered` | `cancelled`), `created_at`.
- **`order_items`**: `id`, `order_id`, `pizza_id`, `pizza_name` *(copia)*, `size` (`small` | `medium` | `large`), `quantity`, `toppings` *(copia de nombres)*, `unit_price`, `line_total`.
- **`settings`**: `whatsapp`, `schedule`, `delivery_fee`, `instagram_url`, `facebook_url`, `tiktok_url`, `accepting_orders`.
- **`admins`**: `user_id`.

</details>

> [!NOTE]
> Los pedidos guardan **copias** del nombre y del precio: si mañana cambia el precio de la Margarita, los pedidos de ayer no cambian.

En pantalla, `small/medium/large` se muestran como **Personal / Mediana / Familiar**, y los estados como **Nuevo** · **En preparación** · **Listo** · **Entregado** · **Cancelado**.

## 3. El pedido seguro: `create_order()`

> [!IMPORTANT]
> El público **no puede escribir** en `orders` directamente. La única puerta es esta función, y **el precio lo calcula ella**.

```
create_order(customer jsonb, items jsonb) → devuelve el código (ej. "DQ-0042")
```

| Paso | Qué revisa o hace |
|---|---|
| 1. | `settings.accepting_orders` es verdadero |
| 2. | Nombre (2–60 letras), celular boliviano (8 dígitos, empieza con 6 o 7), dirección si es delivery, entre 1 y 10 pizzas, cantidad de 1 a 10 |
| 3. | Cada pizza existe y está visible; si lleva ingredientes, es la de `is_custom` y son **4 o menos, sin repetir y disponibles** |
| 4. | **Busca los precios en las tablas**: tamaño + ingredientes, × cantidad, + delivery si corresponde |
| 5. | Guarda `orders` y `order_items` y devuelve el código |

**Reglas técnicas:** `security definer`, `set search_path = ''`, `revoke execute ... from public, anon, authenticated` y `grant execute ... to anon` (**solo** el visitante: el sitio siempre crea pedidos sin sesión; migración `001`). Si algo no cumple, lanza un error con un mensaje en español que la Action muestra al cliente.

> [!NOTE]
> **Advertencias aceptadas del Security Advisor de Supabase:**
> - *"Public Can Execute SECURITY DEFINER Function"* sobre `create_order`: es **a propósito**, es la única puerta para crear pedidos y valida todo por dentro (ver la prueba de seguridad, escenario 4).
> - *"Leaked Password Protection Disabled"*: solo se puede activar en el plan Pro. Los registros están cerrados y el admin usa una contraseña larga y única.

> [!TIP]
> **Para el video:** abre las herramientas del navegador → *Network*, envía un pedido y muestra que en la petición no viaja ningún precio. Luego agrega `"price": 1` a mano: el pedido se guarda con el precio correcto.

## 4. Fotos (Storage)

- Un bucket `images` **público para ver** y **escribible solo por el admin**.
- Mientras `image_url` esté vacío, el sitio usa la foto que viene en el proyecto (`src/assets/`) según el `slug`.
- El panel convierte la foto a WebP en el navegador y la envía a una Action, que la sube desde el servidor.
- Al reemplazar o borrar una foto, la vieja se elimina para no gastar espacio.

## 5. Cómo se reconoce al admin

- `private.is_admin()`: devuelve verdadero si el usuario está en `admins`. Va en el esquema `private` para que no se pueda llamar desde internet. Las políticas RLS la usan.
- El middleware y las Actions comprueban al admin **leyendo su propia fila** en `admins` (política "cada usuario lee solo su fila").
- Al rol `anon` se le retiran los permisos de escritura en todas las tablas.

## 6. Archivos

| Archivo | Para qué |
|---|---|
| `supabase/schema.sql` | Crea todo lo anterior + **datos de ejemplo** (7 opciones, 10 ingredientes y `settings` del PRD). Se puede volver a correr sin romper nada |
| `supabase/migrations/001_….sql` | Cada cambio posterior, numerado y con `if not exists` |
| `supabase/make-admin.sql` | Convierte a un usuario en admin (se cambia el correo antes de correrlo) |

> [!WARNING]
> Toda tabla nueva lleva **RLS desde el primer momento** y casos nuevos en la prueba de seguridad.

## 7. La prueba de seguridad (`npm run security-test`)

Intenta "atacar" en cuatro escenarios. **Todo debe salir BLOQUEADO:**

| Escenario | Qué intenta |
|---|---|
| Con la llave pública | Leer pedidos, ver pizzas ocultas, crear/editar/borrar en cualquier tabla, hacerse admin, subir fotos, registrarse |
| Con sesión de un usuario que **no** es admin | Lo mismo que arriba |
| Llamando a las Actions del panel sin sesión | Cambiar estados, editar precios, borrar |
| `create_order()` con trampa | 5 ingredientes, pizza oculta, ingrediente agotado, cantidad 99 o un campo `price` inventado → rechazado o con el precio correcto |

## 8. Límites del plan gratis

*(Confírmalos en supabase.com/pricing: pueden cambiar.)*

| Límite |
|---|
| 2 proyectos activos por cuenta |
| 500 MB de base de datos |
| 1 GB de fotos · 5 GB de transferencia al mes |
| **Se pausa tras 7 días sin actividad**; se reactiva con un clic |
| No cobra por consulta: se paga por espacio y transferencia |
