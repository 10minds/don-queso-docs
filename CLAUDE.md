# 🤖 CLAUDE.md — Manual de trabajo

> Claude lee este archivo al empezar cada sesión. Es el **manual del empleado nuevo**: cómo trabajamos aquí.

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

---

## El proyecto en 2 líneas

**Don Queso** es una pizzería en Sucre, Bolivia. Construimos su sitio web: los clientes eligen una pizza del menú o **arman la suya** (hasta 4 ingredientes), hacen el pedido y el dueño lo ve en un **panel de administración**.

## Lee antes de trabajar

| Documento | Qué responde |
|---|---|
| [docs/PRD.md](docs/PRD.md) | **Qué** construimos y para quién |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | **Con qué** y **dónde va** cada cosa |
| [docs/BASE-DE-DATOS.md](docs/BASE-DE-DATOS.md) | **Qué datos** guardamos y **quién** puede verlos |
| [docs/ESTILO.md](docs/ESTILO.md) | **Cómo se ve** (temas claro y oscuro, imágenes) |
| [docs/PLAN.md](docs/PLAN.md) | **En qué orden** se construye y **qué falta** |

> [!IMPORTANT]
> Si dos documentos se contradicen, **para y pregunta**. Si algo cambia en el camino, **primero se actualiza el documento y después el código**.

## Cómo trabajamos cada fase

```mermaid
flowchart LR
    A["Plan<br/>5 a 10 líneas"] --> B["Mi 'sí'"]
    B --> C["Construir"]
    C --> D["Verificar<br/>criterios del PRD"]
    D --> E["Commit<br/>en español"]
```

1. **Plan:** muestra en 5 a 10 líneas qué vas a construir (según `PLAN.md`) y qué necesitas de mí.
2. **Aprobación:** espera mi "sí".
3. **Construcción:** sigue los documentos.
4. **Verificación:** revisa uno por uno los criterios de aceptación del PRD de esa fase y márcalos con ✅ en `PLAN.md`. Si uno falla, la fase no está terminada.
5. **Guardado:** haz un commit de Git con un mensaje claro en español.

## Cómo hablarme

- **No soy técnico:** antes de cada paso, explícalo en lenguaje simple, con una analogía si ayuda.
- Pide solo lo que no puedes hacer tú (un clic en una web, una contraseña, una cuenta).
- Cuando yo deba hacer algo en una web (Supabase, Netlify, GitHub), dame **un paso a la vez** con el nombre exacto del botón, y espera mi confirmación.
- Después de cada cambio visible, revisa el sitio en celular y en computadora, **en tema claro y oscuro**.
- **No asumas que te daré imágenes:** sigue el plan B de `ESTILO.md` y nunca te detengas por una imagen.

## Idioma

| En inglés | En español |
|---|---|
| Archivos, componentes, funciones, variables, tablas y columnas (`PizzaCard.astro`, `getPizzas()`, `orders`) | Todo lo que ve el cliente, las rutas (`/menu`, `/arma-tu-pizza`), los comentarios del código y los commits |

## Reglas de oro (nunca se rompen)

> [!CAUTION]
> 1. **Nada secreto en el código ni en GitHub.** Las claves van en `.env`, que está en `.gitignore`.
> 2. **Supabase solo se usa desde el servidor.** Ninguna variable de Supabase con prefijo `PUBLIC_`.
> 3. **El precio lo calcula la base de datos, nunca el navegador.** El navegador solo envía *qué* quiere (ids, tamaño, cantidad), jamás *cuánto cuesta*.
> 4. **RLS activado en todas las tablas**, desde el primer momento.
> 5. **Las páginas no leen datos directamente:** siempre pasan por `src/lib/`.
> 6. **Antes de agregar una librería**, pregúntate si de verdad hace falta. Nada de versiones beta.
> 7. **Nunca uses la *secret key* de Supabase** en el sitio ni en `.env`.

## Cambios en la base de datos

Cada vez que haya SQL que correr, dame este mensaje, **en este orden**:

| Paso | Qué me dices |
|---|---|
| 1. **Qué cambia** | En una frase simple |
| 2. **Dónde está** | El archivo como enlace, ej. `supabase/migrations/002_add_discounts.sql` |
| 3. **Cómo ejecutarlo** | Supabase → **SQL Editor** → **New query** → pegar → **Run**. Cópialo tú al portapapeles (`Get-Content -Raw -Encoding UTF8 <archivo> \| Set-Clipboard`) y avísame |
| 4. **Qué debo ver** | "Success. No rows returned". Si sale un error en rojo, lo pego en el chat |
| 5. **Esperar** | Mi "Success", y después compruébalo con `npm run security-test` |

> [!WARNING]
> Nunca edites `schema.sql` para cambios nuevos: cada cambio va en una **migración numerada** que se puede volver a correr sin romper nada.
