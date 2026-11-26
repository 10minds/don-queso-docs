# 🏗️ ARQUITECTURA — Con qué se construye y dónde va cada cosa

> El **plano de la cocina**: qué herramientas usamos, dónde se guarda cada cosa y cómo se conectan el cliente, el panel y la base de datos.

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide-F56565?style=for-the-badge&logo=lucide&logoColor=white)

---

## 1. El panorama

```mermaid
flowchart LR
    subgraph N["Navegador"]
        C["Cliente"]
        A["Dueño"]
    end
    subgraph S["Servidor · Netlify"]
        P["Astro arma<br/>las páginas"]
        AC["Actions<br/>validan con zod"]
        M["Middleware<br/>revisa la sesión"]
    end
    subgraph D["Supabase"]
        T[("Menú, pedidos,<br/>configuración")]
        F["create_order()<br/>calcula el precio"]
        R{{"RLS"}}
    end
    C -->|"ve páginas"| P
    C -->|"envía pedido<br/>(sin precios)"| AC
    A -->|"/admin"| M
    P --> T
    AC --> F --> T
    M --> T
    R -.protege.- T
```

> [!NOTE]
> **Una tienda con vitrina y trastienda en el mismo local:** el sitio público y el panel viven en el mismo proyecto y usan la misma base de datos.

## 2. Tecnologías

| Herramienta | Para qué | Analogía |
|---|---|---|
| **Astro** (última estable) + **TypeScript** | Arma las páginas en el servidor | El cocinero que prepara cada plato antes de servirlo |
| **Tailwind CSS v4** | Estilos y temas claro/oscuro | La caja de pinturas con colores ya mezclados |
| **Componentes propios estilo shadcn/ui** | Botones, tarjetas y diálogos consistentes | Moldes de galleta: todos salen iguales |
| **Supabase** (plan gratis) | Base de datos, login del admin y fotos | La bodega con candado |
| **Netlify** (plan gratis) | Publica el sitio en internet | El local en la avenida |
| **Lucide** (`@lucide/astro`) | Íconos | — |

> [!TIP]
> **¿Por qué no React?** shadcn/ui original es de React. Aquí recreamos su estilo con Tailwind en componentes `.astro`, y la interacción (armador, carrito, cambio de tema) se resuelve con pequeños `<script>`. Menos piezas, más fácil de entender.
>
> **¿Por qué Netlify?** GitHub Pages solo sirve páginas fijas (no lee Supabase en vivo) y Vercel gratis no permite uso comercial.

**Versiones:** exactas (`--save-exact`) y con al menos 2 semanas de publicadas (`npm view <paquete> time`).

## 3. Carpetas

```
src/
├── config/business.ts      ← datos por defecto del negocio (si Supabase no responde)
├── styles/global.css       ← colores (claro y oscuro), tipografías y radios: UN solo lugar
├── types/                  ← cómo es una Pizza, un Topping, un Order
├── lib/
│   ├── supabase.ts         ← crea el cliente de Supabase (solo servidor)
│   ├── menu.ts             ← ÚNICA puerta para leer pizzas e ingredientes (sitio público)
│   ├── menu-admin.ts       ← pizzas, ingredientes y fotos para el panel (con la sesión del admin)
│   ├── auth.ts             ← ¿quién es y es admin? (getClaims + tabla admins)
│   ├── orders.ts           ← ÚNICA puerta para crear y leer pedidos
│   ├── settings.ts         ← ÚNICA puerta para los datos del negocio
│   └── price.ts            ← solo para MOSTRAR precios; el oficial lo calcula Supabase
├── components/
│   ├── ui/                 ← Button, Card, Badge, Input, Dialog, Toast, ThemeToggle
│   ├── menu/               ← PizzaCard, SizePicker
│   ├── builder/            ← PizzaCanvas, ToppingPicker, PriceBar
│   ├── sections/           ← Hero, MenuPreview, BuilderTeaser, HowToOrder, About, Location
│   ├── layout/             ← Header, Footer, WhatsAppButton
│   └── admin/              ← Sidebar, OrdersTable, PizzaForm…
├── actions/index.ts        ← createOrder (público) y acciones del panel (admin)
├── layouts/                ← BaseLayout (SEO, fuentes, script del tema) y AdminLayout
├── pages/                  ← rutas (ver abajo)
└── middleware.ts           ← protege /admin y agrega cabeceras de seguridad
supabase/
├── schema.sql              ← base de datos inicial
└── migrations/             ← cambios posteriores numerados
scripts/security-test.mjs   ← "ataque" de prueba
imagenes/                   ← originales (opcionales, no se publican)
```

## 4. Rutas

| Ruta | Qué es |
|---|---|
| `/` | Inicio |
| `/menu` | Las 7 opciones con tamaños |
| `/arma-tu-pizza` | El armador |
| `/pedido` | Carrito + datos del cliente |
| `/pedido/listo?codigo=DQ-0042` | ✅ Confirmación (solo muestra el código, ningún dato personal) |
| `/admin/login` | Ingreso del dueño |
| `/admin/pedidos` | Pedidos (pantalla principal del panel) |
| `/admin/pizzas` · `/admin/ingredientes` | Editar el menú |
| `/admin/configuracion` | Datos del negocio |

Las páginas públicas usan `prerender = false` para leer Supabase en vivo.

## 5. Cómo funcionan las piezas clave

### El armador (`components/builder/`)
- Una imagen de la pizza base vista desde arriba y, encima, cada ingrediente como **unidades repetidas** (ej. 8 rodajas de pepperoni) en posiciones fijas por ingrediente, cada una con un giro distinto.
- Al elegir un ingrediente, sus unidades "caen" sobre la pizza (200 ms). Con "reducir movimiento" aparecen sin animación.
- Al llegar a 4, los demás botones quedan deshabilitados.

### El carrito
- Vive en `/pedido` (no hay cajón lateral): el ícono de la bolsa en el encabezado muestra cuántas pizzas hay. La lógica está en `src/scripts/cart.ts`.
- Se guarda en `localStorage` con **solo ids, tamaño y cantidad**. Los precios que ve el cliente son informativos.

### El pedido seguro (la parte que más importa)

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as Action createOrder
    participant DB as create_order()
    C->>A: datos + [{ pizzaId, size, quantity, toppingIds }]
    Note over C,A: ❌ No viaja ningún precio
    A->>A: valida con zod (celular, máx. 10 pizzas, máx. 4 ingredientes)
    A->>DB: rpc('create_order')
    DB->>DB: busca precios en las tablas y calcula el total
    DB-->>A: código DQ-0042
    A-->>C: /pedido/listo?codigo=DQ-0042
```

> [!IMPORTANT]
> Aunque alguien edite la petición en las herramientas del navegador, solo puede cambiar **qué pide**, nunca **cuánto paga**. Ver [BASE-DE-DATOS.md](BASE-DE-DATOS.md).

### El tema claro/oscuro
- Script corto en el `<head>` de `BaseLayout`: lee `localStorage` o `prefers-color-scheme` y pone la clase `dark` en `<html>` **antes** de pintar.
- `ThemeToggle` cambia la clase y guarda la elección. Detalles en [ESTILO.md](ESTILO.md).

## 6. Seguridad básica (para explicar en el video)

| Regla | Por qué |
|---|---|
| `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY` en `astro:env` con `context: 'server', access: 'secret'` | Así nunca llegan al navegador. **Nunca** con prefijo `PUBLIC_` |
| `.env` en `.gitignore`; `.env.example` sin valores | Las llaves no se suben a GitHub |
| Columnas explícitas (`select('name, price_small')`), nunca `select('*')` | Todo lo que va en el HTML se puede leer |
| Login con `@supabase/ssr` y cookies `HttpOnly`, `Secure`, `SameSite=Lax` | El navegador no puede leer la sesión |
| ✅ El middleware usa `getClaims()` o `getUser()`, **nunca** `getSession()` | `getSession()` no valida la sesión |
| **Cada Action del panel comprueba al inicio que el usuario sea admin** | Las Actions viven en `/_actions/*`, fuera de `/admin`. Además, el middleware corta `/_actions/admin.*` sin sesión de admin **antes** de validar los datos (doble candado) |
| `/admin` con `Cache-Control: no-store` y `noindex` | No se guarda en caché ni aparece en Google |
| Cabeceras de seguridad en `netlify.toml` y en `middleware.ts` | Netlify no aplica las de `netlify.toml` a las páginas del servidor |
| `npm audit` y `/security-review` antes de publicar | Revisión automática |

## 7. Lecciones aprendidas

<details>
<summary><b>Errores conocidos y cómo evitarlos</b> (clic para abrir)</summary>

- **Pizza inexistente:** `return new Response(null, { status: 404 })`, no `Astro.rewrite('/404')`.
- **Windows:** agrega `vite.optimizeDeps.include: ['astro/actions/runtime/entrypoints/client.js']` en `astro.config.mjs`. Si aparece `EPERM`, detén el servidor y borra `node_modules/.vite`.
- **Íconos:** revisa el nombre exacto en `node_modules/@lucide/astro/src/icons/` (ej. `trash`, no `trash-2`) e impórtalo por su ruta: `import Pizza from '@lucide/astro/icons/pizza'`.
- **Salir del panel:** "Salir" hace POST a `/admin/login`; el middleware solo redirige de login a `/admin` en GET.
- **Datos del negocio:** se cargan una vez en el middleware (`Astro.locals.settings`), con los valores de `config/business.ts` si Supabase no responde.
- **Animaciones:** si el panel del navegador está oculto, las animaciones al hacer scroll no se disparan; pruébalas con un navegador visible.

</details>
