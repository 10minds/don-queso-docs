# 🍕 Don Queso · Documentación del proyecto

Estos son los documentos con los que una IA (**Claude Code**) construyó, de cero, la web completa de **Don Queso**, una pizzería: menú, armador de pizzas, carrito, pedidos en línea y un panel de administración, con base de datos y publicada en internet.

**🌐 Web en vivo:** https://don-queso-web.netlify.app

> Aquí solo está la **documentación**. El código del sitio es privado.
> La idea es que la uses como **plantilla** para el proyecto de tu propio negocio.

---

## ¿Por qué empezar con documentos?

Antes de escribir una línea de código, decidimos **qué** construir, **con qué**, **qué datos** guardar y **cómo** debía verse. Con eso, la IA trabajó por etapas y verificó cada una antes de seguir. Como en una cocina: primero la receta, después los ingredientes, y recién ahí se prende el horno.

## Los documentos

| Archivo | Qué responde |
|---|---|
| [CLAUDE.md](CLAUDE.md) | El **manual de trabajo** para la IA: cómo trabajamos, cómo hablarme, reglas de oro de seguridad |
| [docs/PRD.md](docs/PRD.md) | **Qué** construimos y para quién: menú, historias de usuario y criterios de aceptación |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | **Con qué** y **dónde va** cada cosa: tecnologías, carpetas, rutas y seguridad |
| [docs/BASE-DE-DATOS.md](docs/BASE-DE-DATOS.md) | **Qué datos** se guardan y **quién** puede verlos (RLS) |
| [docs/ESTILO.md](docs/ESTILO.md) | **Cómo se ve**: colores, temas claro y oscuro, componentes e imágenes |
| [docs/PLAN.md](docs/PLAN.md) | **En qué orden** se construyó, con cada criterio verificado ✅ |

## Tecnologías

[Astro](https://astro.build) · TypeScript · [Tailwind CSS v4](https://tailwindcss.com) · [Supabase](https://supabase.com) · [Netlify](https://www.netlify.com) · [Lucide](https://lucide.dev) · [Claude Code](https://claude.com/claude-code)

## Cómo usarlo para tu proyecto

1. Copia `CLAUDE.md` y la carpeta `docs/` a una carpeta vacía.
2. Cambia los datos del negocio en `docs/PRD.md` (nombre, productos, precios, horario).
3. Ajusta colores y tipografías en `docs/ESTILO.md`.
4. Abre la carpeta con Claude Code y pídele: *"Lee CLAUDE.md y comencemos con la fase 1"*.

---

Hecho por **10Minds**.
