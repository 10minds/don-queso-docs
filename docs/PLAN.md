# ✅ PLAN — En qué orden se construye

> La **receta paso a paso**. También es la **memoria del proyecto**: la IA marca ✅ cada tarea terminada, así cualquier sesión nueva sabe dónde quedamos.

![Estado](https://img.shields.io/badge/estado-Fase_4_·_publicado-3F7D3A?style=for-the-badge)

```mermaid
flowchart LR
    F1["Fase 1<br/>Sitio local"] --> F2["Fase 2<br/>Supabase y pedidos"]
    F2 --> F3["Fase 3<br/>Panel admin"]
    F3 --> F4["Fase 4<br/>Publicar"]
```

> [!NOTE]
> Cada fase sigue el ciclo de `CLAUDE.md`: **plan → mi "sí" → construir → verificar → commit**.

| Fase | Qué se logra | Historias del PRD | Cuentas que necesito |
|---|---|---|---|
| 1 | El sitio funcionando en mi computadora | H1 · H2 · H3 · H4 | Ninguna |
| 2 | Menú desde la base de datos y pedidos seguros | H5 | Supabase |
| 3 | El dueño maneja todo desde `/admin` | H6 · H7 · H8 · H9 | — |
| 4 | El sitio en internet, rápido y seguro | Todas | GitHub · Netlify |

---

## Fase 1 — El sitio en mi computadora

** La IA:**
- [x] ✅ Crear el proyecto Astro en una carpeta temporal y moverlo a la raíz (la carpeta no está vacía). Borrar el `AGENTS.md` que trae Astro.
- [x] ✅ Tailwind y Netlify instalados a mano con versiones exactas de al menos 2 semanas (`astro add` instalaba versiones más nuevas).
- [x] ✅ Colores **claro y oscuro**, tipografías y componentes `ui/` según `ESTILO.md` (incluido `ThemeToggle`).
- [x] ✅ Revisar `imagenes/`, mostrarme qué encontró y aplicar el plan B a lo que falte (ver `ESTILO.md`). Todo en WebP en `src/assets/`.
- [x] ✅ Datos de ejemplo: pizzas e ingredientes en `src/data/`, negocio en `src/config/business.ts` (queda como respaldo en la Fase 2), leídos **solo** a través de `lib/menu.ts` y `lib/settings.ts`.
- [x] ✅ Inicio con animación de entrada, `/menu`, `/arma-tu-pizza` y carrito.
- [x] ✅ `/pedido` con el formulario completo (el envío real llega en la Fase 2).
- [x] ✅ Favicon y logo.
- [x] ✅ `npx astro check` y `npm run build` sin errores; revisado en celular y computadora, en ambos temas.

** Yo:** nada, solo mirar y opinar.

** Verificación (criterios del PRD de esta fase):**
- ✅ H1·CA1 `/menu` muestra las 7 opciones con foto, descripción y precio ("desde Bs X" en "Arma tu pizza").
- ✅ H1·CA2 Al cambiar el tamaño, el precio se actualiza (Margarita Familiar → Bs 80).
- ✅ H2·CA1 Inicio con portada, pizzas, "Arma tu pizza", cómo pedir, nosotros y ubicación.
- ✅ H2·CA2 Animación de entrada suave; se desactiva con "reducir movimiento" (`prefers-reduced-motion`).
- ✅ H2·CA3 Tema claro/oscuro con botón; la elección se recuerda al recargar.
- ✅ H3·CA1 Tamaño + hasta 4 ingredientes; cada uno aparece sobre la pizza.
- ✅ H3·CA2 Al llegar a 4, los demás se desactivan con el aviso "Máximo 4 ingredientes".
- ✅ H3·CA3 Precio en vivo (Familiar + albahaca, pepperoni, champiñones, choclo = Bs 88).
- ✅ H4·CA1 El carrito guarda las pizzas al recargar (solo ids, tamaño y cantidad).
- ✅ H4·CA2 Cantidades de 1 a 10 y botón "Quitar".
- ⏳ H5 Formulario completo y validado; el envío real (CA2, CA3, CA4 con Supabase) llega en la Fase 2.

---

## Fase 2 — Supabase: menú y pedidos reales

** La IA:**
- [x] ✅ Instalar `@supabase/supabase-js` y `@supabase/ssr`; declarar las variables en `astro.config.mjs` (`env.schema`, solo servidor). Crear `.env.example` y un `.env` vacío.
- [x] ✅ Escribir `supabase/schema.sql` según `BASE-DE-DATOS.md` (tablas, RLS, `create_order()`, bucket y datos de ejemplo).
- [x] ✅ Cambiar `lib/menu.ts` y `lib/settings.ts` para leer de Supabase (las páginas no se tocan).
- [x] ✅ Action `createOrder` + `/pedido/listo` con el código y el botón de WhatsApp.
- [x] ✅ Primera versión de `scripts/security-test.mjs` (llave pública + `create_order()` con trampa); en la Fase 3 se suman los demás escenarios.

** Yo** (la IA me guía un paso a la vez):
1. supabase.com → **New project**: nombre `don-queso`, contraseña de base de datos (la guardo) y la región más cercana.
2. **SQL Editor** → New query → pegar `schema.sql` → **Run**.
3. Copiar en `.env` la **Project URL** (*Project Settings → Data API*, solo `https://xxxx.supabase.co`) y la **Publishable key** (*Project Settings → API Keys*).

> [!CAUTION]
> Las llaves **las pego yo** en `.env`. La IA nunca las escribe ni las lee.

** Verificar:** hacer un pedido y verlo en *Table Editor → orders* con el total correcto.

** Verificación (criterios del PRD de esta fase):**
- ✅ H5·CA1 `/pedido` pide nombre, celular de 8 dígitos, recojo o delivery (con dirección), forma de pago y nota opcional.
- ✅ H5·CA2 Al enviar se ve `/pedido/listo` con el código (DQ-0002) y el botón "Avisar por WhatsApp" con el mensaje del PRD.
- ✅ H5·CA3 El total lo calcula el servidor: pedidos con `"price": 1` se guardaron con Bs 35; el pedido normal con Bs 222 (comprobado en *Table Editor → orders*).
- ✅ H5·CA4 Con `accepting_orders = false` el sitio muestra el aviso, desactiva el botón y la Action responde 403.
- ✅ `npm run security-test`: 24 de 24 BLOQUEADO. La llave no aparece en el código que recibe el navegador.

---

## Fase 3 — Panel de administración

** La IA:**
- [x] ✅ Login con Supabase Auth y cookies seguras; `middleware.ts` protege `/admin`.
- [x] ✅ `/admin/pedidos`: lista, filtros por estado, detalle, cambio de estado, recarga cada 30 s.
- [x] ✅ `/admin/pizzas` e `/admin/ingredientes`: editar, ocultar, agotar, subir foto.
- [x] ✅ `/admin/configuracion`: datos del negocio e interruptor "Aceptando pedidos".
- [x] ✅ Cada Action del panel comprueba que el usuario sea admin (y el middleware lo revisa antes en `/_actions/admin.*`).
- [x] ✅ `scripts/security-test.mjs` con todos los casos de `BASE-DE-DATOS.md`.

** Yo:**
1. **Authentication → Users → Add user → Create new user**: mi correo y una contraseña, con "Auto Confirm User".
2. En el SQL Editor: correr `supabase/make-admin.sql` (está en el código del proyecto) cambiando el correo.
3. Crear un **segundo usuario de prueba** (ej. `prueba@donqueso.bo`) **sin** agregarlo a `admins`, y poner su correo y contraseña en `.env` (`TEST_USER_EMAIL`, `TEST_USER_PASSWORD`).
4. **Authentication → Sign In / Providers**: desactivar **"Allow new users to sign up"**.

** Verificar:** `npm run security-test` con todo **BLOQUEADO**; cambiar un precio en `/admin` y verlo en el sitio.

** Verificación (criterios del PRD de esta fase):**
- ✅ H6·CA1 Sin sesión de administrador, `/admin`, `/admin/pedidos`, `/admin/pizzas`, `/admin/ingredientes` y `/admin/configuracion` llevan al login. Un usuario que no es admin no puede entrar. "Salir" cierra la sesión.
- ✅ H7·CA1 `/admin/pedidos` lista los pedidos (los más recientes primero) y se actualizó sola a los 30 segundos.
- ✅ H7·CA2 Estados Nuevo → En preparación → Listo → Entregado (o Cancelado, con confirmación): DQ-0002 pasó a "En preparación".
- ✅ H7·CA3 El detalle muestra pizzas, ingredientes, datos del cliente, subtotal, delivery y total.
- ✅ H7·CA4 Paginador de 20 en 20 (probado con páginas de 1): Anterior · Página 2 de 2 · Siguiente, conserva el filtro y una página inexistente vuelve a la 1.
- ✅ H7·CA5 Pestañas "En curso" e "Historial": DQ-0002 y DQ-0004 pasaron a Historial → Entregados al marcarlos como entregados; el detalle de un pedido cerrado vuelve al Historial. Columna **Fecha** en la tabla y en las tarjetas.
- ✅ H8·CA1 Margarita Personal cambiada a Bs 36 en el panel y vista así en `/menu` (luego devuelta a Bs 35). Ocultar/mostrar pizza y subir foto (WebP en Supabase Storage; la foto vieja se borra).
- ✅ H8·CA2 Choclo marcado como agotado desapareció del armador; al reactivarlo volvió.
- ✅ H9·CA1 WhatsApp, horario, costo de delivery y redes se guardan desde `/admin/configuracion`.
- ✅ H9·CA2 El interruptor "Aceptando pedidos" pausa y reabre al instante.
- ✅ `npm run security-test`: 52 de 52 BLOQUEADO (llave pública, usuario no admin, panel sin sesión y `create_order()` con trampa).

---

## Fase 4 — Publicar en internet

** La IA:**
- [x] ✅ `.env`, `node_modules` e `imagenes/` en `.gitignore`; `npm audit` explicado en simple (10 avisos moderados en herramientas de empaquetado de Netlify; la "solución" bajaría el adaptador a una versión incompatible con Astro 7, no se aplica).
- [x] ✅ `netlify.toml` (build, Node 24 LTS, cabeceras de seguridad) y `.gitattributes` (`* text=auto eol=lf`).
- [x] ✅ Subido a GitHub con GitHub CLI al repositorio privado [`10minds/don-queso-web`](https://github.com/10minds/don-queso-web) (cuenta 10minds conectada con `gh auth login --web`).
- [x] ✅ URL publicada en `site` de `astro.config.mjs`: **https://don-queso-web.netlify.app**.
- [x] ✅ Lighthouse en celular sobre inicio, menú y armador; corregido hasta 90+.

  | Página | Antes (Rendimiento / Accesibilidad) | Después (Rend · Acc · Buenas prácticas · SEO) |
  |---|---|---|
  | Inicio | LCP 4,9 s · Acc 92 | 94–98 · 100 · 100 · 100 (LCP 2,0–2,7 s) |
  | Menú | 93 · 100 | 97–99 · 100 · 100 · 100 |
  | Armador | 89 · 100 | 98 · 100 · 100 · 100 |

  Cambios: portada a calidad 60 y tamaños para celular, fotos al tamaño en que se ven, copia de 30 s en la CDN de Netlify (inicio, menú y armador) y listas de definición corregidas.

> [!WARNING]
> Nunca `npm audit fix --force` si propone bajar la versión de Astro.

** Yo:**
1. Netlify → *Add new project* → *Import an existing project* → *GitHub* → elegir el repo → **Deploy**.
2. *Project configuration → Environment variables*: agregar `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY` (sin marcar "Contains secret values").
3. *Project configuration → General*: desactivar el sello **"Powered by Netlify"**. ⏳ Solo se puede con un plan pagado: se dejó visible y el sitio le deja libre su espacio (ver `ESTILO.md`).
4. *Project configuration → Access & security → Visitor access*: quitar la protección de visitantes (venía activada).

** Verificar (el cierre del video):**
- [x] ✅ Pedido desde el celular (DQ-0007, Chuquisaqueña Personal) visto en el panel publicado con **Bs 45**.
- [x] ✅ *Network*: la petición solo lleva ids, tamaño y cantidad. *Sources*: ningún JavaScript del navegador contiene la llave ni la URL de Supabase. Petición trucada con `"price": 1` y `"total": 1` (DQ-0008, Margarita Familiar) guardada con **Bs 80**.
- [x] ✅ `npm run security-test -- https://don-queso-web.netlify.app`: **53 de 53 BLOQUEADO**.
- [x] ✅ Supabase → **Advisors → Security**: la advertencia sobre usuarios con sesión se cerró con la migración `001`. Quedan 2 advertencias **aceptadas y documentadas** en `BASE-DE-DATOS.md` (el público usa `create_order` a propósito; la protección de contraseñas filtradas es del plan Pro).

> [!TIP]
> Desde aquí, **guardar = publicar**: cada `git push` actualiza el sitio solo.

---

## Registro

| Fecha | Qué se hizo |
|---|---|
| 2026-11-25 | Insignias de las tarjetas alineadas con la tarjeta y un poco más grandes; avisos arriba a la derecha con ícono de color |
| 2026-11-25 | Armador: precio y "Agregar al pedido" en la tarjeta "Tu pizza" (sin barra fija). |
| 2026-11-25 | Fase 4 terminada: publicado en https://don-queso-web.netlify.app (repo privado 10minds/don-queso-web), Lighthouse 90+ y seguridad verificada |
| 2026-11-25 | Panel: paginador, columna Fecha e Historial de pedidos (Entregados y Cancelados) |
| 2026-11-25 | Fase 3 terminada: panel /admin con login, pedidos, pizzas, ingredientes, configuración y prueba de seguridad completa |
| 2026-11-25 | Fase 2 terminada: menú desde Supabase, pedidos con precio calculado por la base de datos y prueba de seguridad |
| 2026-11-25 | Fase 1 terminada: sitio local con inicio, menú, armador, carrito y formulario de pedido |
