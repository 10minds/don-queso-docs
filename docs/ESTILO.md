# 🎨 ESTILO — Cómo se ve Don Queso

> La **decoración del local**: colores, letras, componentes, animaciones e imágenes.
> Sensación buscada: **pulcro, cálido y apetitoso**. Mucho espacio, fotos protagonistas y nada recargado.

![Tailwind](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn](https://img.shields.io/badge/Estilo_shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Lucide](https://img.shields.io/badge/Íconos_Lucide-F56565?style=for-the-badge&logo=lucide&logoColor=white)
![Temas](https://img.shields.io/badge/Tema-Claro_%2B_Oscuro-1C1917?style=for-the-badge)

---

## 1. Temas: claro y oscuro

| | Claro | Oscuro |
|---|---|---|
| **Sensación** | Crema cálido, como papel de pizzería | **Carbón cálido**, moderno y acogedor, como un horno de leña de noche. **No es negro puro** |
| **Fondo** | Crema `#FFFBF5` | Carbón `#1C1917` (Tailwind *stone-900*) |
| **Paleta base** | Tailwind *stone* claro | Tailwind *stone* oscuro: grises con un toque cálido, combinan con el rojo y el amarillo |

**Cómo funciona:**
- La primera vez se usa el tema del celular o la computadora (`prefers-color-scheme`).
- Un botón con ícono / en el encabezado lo cambia, y la elección se guarda (`localStorage`).
- Un pequeño script en el `<head>` aplica el tema **antes** de pintar la página: así no hay "parpadeo" blanco.
- En Tailwind v4: `@custom-variant dark (&:where(.dark, .dark *));` y la clase `dark` va en `<html>`.
- `<meta name="theme-color">` con un valor por tema (color de la barra del navegador en celulares).

> [!TIP]
> Las variables de color cambian solas con el tema. Los componentes **nunca** escriben `dark:bg-black`: usan `bg-background`, `bg-surface`, etc.

## 2. Colores

Todos viven en `src/styles/global.css` y se usan por **función**, no por nombre (`bg-primary`, no `bg-red`).

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `--color-primary` | ![](https://img.shields.io/badge/%20-B42318?style=flat-square) `#B42318` | ![](https://img.shields.io/badge/%20-B42318?style=flat-square) `#B42318` | Fondo de botones principales (texto blanco encima) |
| `--color-primary-text` | ![](https://img.shields.io/badge/%20-B42318?style=flat-square) `#B42318` | ![](https://img.shields.io/badge/%20-FF8A80?style=flat-square) `#FF8A80` | Precios y enlaces sobre el fondo |
| `--color-accent` | ![](https://img.shields.io/badge/%20-F2B705?style=flat-square) `#F2B705` | ![](https://img.shields.io/badge/%20-F2B705?style=flat-square) `#F2B705` | Detalles "queso": insignia "La de la casa" (texto oscuro encima) |
| `--color-basil` | ![](https://img.shields.io/badge/%20-3F7D3A?style=flat-square) `#3F7D3A` | ![](https://img.shields.io/badge/%20-6CC46A?style=flat-square) `#6CC46A` | Éxito, "Vegetariana", ingrediente elegido |
| `--color-background` | ![](https://img.shields.io/badge/%20-FFFBF5?style=flat-square) `#FFFBF5` | ![](https://img.shields.io/badge/%20-1C1917?style=flat-square) `#1C1917` | Fondo del sitio |
| `--color-surface` | ![](https://img.shields.io/badge/%20-FFFFFF?style=flat-square) `#FFFFFF` | ![](https://img.shields.io/badge/%20-292524?style=flat-square) `#292524` | Tarjetas, diálogos |
| `--color-text` | ![](https://img.shields.io/badge/%20-1C1917?style=flat-square) `#1C1917` | ![](https://img.shields.io/badge/%20-FAFAF9?style=flat-square) `#FAFAF9` | Texto principal |
| `--color-muted` | ![](https://img.shields.io/badge/%20-78716C?style=flat-square) `#78716C` | ![](https://img.shields.io/badge/%20-A8A29E?style=flat-square) `#A8A29E` | Texto secundario |
| `--color-border` | ![](https://img.shields.io/badge/%20-E7E5E4?style=flat-square) `#E7E5E4` | ![](https://img.shields.io/badge/%20-44403C?style=flat-square) `#44403C` | Bordes y separadores |

✅ **Contraste comprobado (AA, mínimo 4.5:1):** blanco sobre rojo 6.6 · rojo sobre crema 6.4 · `#FF8A80` sobre tarjeta oscura 6.6 · gris sobre tarjeta oscura 6.0 · verde sobre tarjeta oscura 7.0.

> [!WARNING]
> **Nunca negro puro (`#000000`)** en el tema oscuro: se ve duro y anticuado. El fondo más oscuro permitido es `#1C1917`.

Los tonos *hover* y suaves se calculan con `color-mix()`. **Cambiar la marca = cambiar una línea.**

## 3. Tipografías

Se cargan con la API `fonts` de Astro (se sirven desde el propio sitio).

| Uso | Fuente | Por qué |
|---|---|---|
| Títulos | **Fraunces** (600–700) | Serif cálida: toque artesanal |
| Texto e interfaz | **Geist** (400–600) | Limpia y moderna, como shadcn |
| Panel `/admin` | **Geist** | Solo una fuente: es una herramienta de trabajo |

## 4. Componentes (estilo shadcn/ui, hechos en Astro)

Viven en `src/components/ui/`. Las clases se definen una vez en `ui/styles.ts` (`buttonClass`, `cardClass`, `badgeClass`, `inputClass`) y todos las reutilizan.

| Componente | Cómo se ve |
|---|---|
| **Button** | Variantes `primary`, `secondary`, `outline`, `ghost`, `destructive`. `rounded-full`, 44 px de alto, se encoge al presionar (`scale(0.97)`) |
| **Card** | `bg-surface`, `rounded-2xl`, borde fino, sombra muy suave (en oscuro, solo borde); al pasar el mouse sube 2 px |
| **Badge** | Píldora pequeña: "La de la casa", "Agotado", estados de pedido |
| **Input / Select / Textarea** | `rounded-lg`, foco con anillo del color principal; el error aparece en rojo debajo del campo |
| **Dialog** | `<dialog>` nativo con fondo difuminado; el foco empieza en "Cancelar" |
| **Toast** | Aviso **arriba a la derecha** (debajo del encabezado), unos segundos, máximo 3. Empieza con un ícono de color según el mensaje: **verde** (listo), **rojo** (error) o **amarillo** (aviso) |
| **ThemeToggle** | Botón redondo con ícono sol/luna y `aria-label="Cambiar a tema oscuro"` |

> [!IMPORTANT]
> Un solo botón principal por pantalla · íconos de Lucide (nada de emojis en la interfaz del sitio) · títulos en orden (h1 → h2 → h3).

## 5. Animaciones (leves)

| Dónde | Qué pasa |
|---|---|
| **Entrada del inicio** (una vez al cargar) | Titular y botones suben 12 px y aparecen (500 ms, 80 ms entre cada uno). La foto de la portada hace un acercamiento muy leve (escala 1.05 → 1, 1.2 s) |
| **Al hacer scroll** | Las secciones aparecen suavemente con `data-reveal` (una vez, 30–80 ms entre tarjetas). **Nunca** en la imagen principal de la portada: retrasa la carga |
| **Armador** | Los ingredientes "caen" sobre la pizza (200 ms) |
| **Accesibilidad** | Todo se desactiva con `prefers-reduced-motion` |

## 6. Páginas públicas

- **Portada:** foto a todo lo ancho (la mano levantando una porción con el queso chorreando).
  - **Computadora** (`portada-desktop`): la porción está a la **derecha**; a la **izquierda**, sobre la zona oscura de la foto, van el titular, el subtítulo y los botones "Arma tu pizza" y "Ver menú".
  - **Celular** (`portada-mobile`): la porción está **abajo**; el texto va **arriba**.
  - Se cambia con `<picture>` y `media` (no con CSS), para que el celular descargue solo su versión. Un degradado oscuro suave detrás del texto asegura que se lea. El texto es **siempre claro**, en ambos temas, porque va sobre la foto.
- **Encabezado:** en computadora, los enlaces se ven en línea. En celular (menos de 768 px) van dentro de un **botón hamburguesa** (ícono ☰ / ✕, `aria-expanded`) que abre un panel debajo del encabezado; se cierra con ✕, con `Esc` o al elegir un enlace. El tema y la bolsa del pedido siempre quedan visibles.
- **Inicio:** portada → "Nuestras pizzas" → "Arma tu pizza" → "Cómo pedir" (3 pasos) → "Nosotros" → "Dónde estamos" (dirección, horario, botón "Cómo llegar") → pie con redes.
- **Pie de página:** tres bloques: marca (logo, frase y redes) · "Explora" (enlaces) · "Visítanos" (dirección y horario). Las redes (Instagram, Facebook, TikTok) son **íconos redondos** de 44 px; al pasar el mouse suben 2 px, se pintan del color principal y el ícono crece un poco (sin animación con "reducir movimiento").
- **Tarjeta de pizza:** pizza redonda sobre un círculo suave (`surface`), nombre, descripción, "desde Bs 35" y botón. La insignia ("La de la casa", "Vegetariana"…) va en la **esquina superior izquierda de la tarjeta**, alineada con su margen interno, no con la imagen.
- **Armador:** en celular, la pizza arriba (fija al hacer scroll) y los ingredientes abajo en grilla; en computadora, pizza a la izquierda y opciones a la derecha. Al final de las opciones (columna derecha en computadora, debajo de los ingredientes en celular), una tarjeta "Tu pizza" con el resumen, el precio y "Agregar al pedido". **No hay barra fija abajo.**
- **Textos:** hablar de **tú**, frases cortas, botones con la acción ("Agregar al pedido", no "Enviar"). Beneficio antes que característica: "Para compartir entre 4", no "40 cm".

## 7. Panel `/admin`

- **Menú lateral siempre oscuro** (carbón `#1C1917`, nunca negro puro): logo, secciones (Pedidos, Pizzas, Ingredientes, Configuración), "Ver mi sitio" y, abajo, el perfil con "Salir".
- **Contenido en un panel redondeado** que flota sobre el fondo oscuro: blanco en tema claro, `#292524` en tema oscuro. Arriba, la ruta (Panel › Pedidos) y el botón de tema.
- **Pedidos en dos pestañas:** **En curso** (Nuevo, En preparación, Listo) e **Historial** (Entregados y Cancelados), cada una con su número.
- **Listas como tablas** que en celular se ven como tarjetas, con chips de filtro y su número (Nuevos 3 · En preparación 1 · Todos), una columna **Fecha** ("25 nov, 18:42" y debajo "hace 5 min") y un **paginador** de 20 en 20 abajo (Anterior · Página 2 de 5 · Siguiente).
- **Estados de pedido** como insignias: Nuevo (amarillo) · En preparación (azul) · Listo (verde) · Entregado (gris) · Cancelado (rojo).
- Diálogo de confirmación antes de borrar; círculo girando en el botón mientras guarda.

## 8. Imágenes: usa las mías si existen, y si no, resuélvelo tú

> [!IMPORTANT]
> **No asumas que habrá imágenes.** La carpeta `imagenes/` puede estar completa, a medias o vacía. **Nunca detengas el trabajo por una imagen:** usa el plan B de la tabla y sigue.

### Qué imágenes necesita el sitio

| Archivo esperado en `imagenes/` | Qué es | Si existe | Si no existe |
|---|---|---|---|
| `portada-desktop.jpg` | Mano levantando una porción con queso chorreando; porción a la derecha, izquierda vacía y oscura | Úsala | Foto libre de Unsplash ("pizza cheese pull", horizontal). Si el lado izquierdo no es oscuro, oscurécelo con un degradado CSS |
| `portada-mobile.jpg` | La misma escena en vertical: porción abajo, arriba vacío | Úsala | Recorta la de computadora con `<Image>` en 4:5, centrada en la porción. Si no hay ninguna, foto libre vertical |
| `nosotros.jpg` | Los dueños italianos con sus pizzas | Úsala | Foto libre de Unsplash de un horno de leña o un local acogedor, **sin personas** (no inventes dueños con fotos de desconocidos) |
| `pizza-margarita.png` · `pizza-pepperoni.png` · `pizza-hawaiana.png` · `pizza-vegetariana.png` · `pizza-don-queso.png` · `pizza-chuquisaquena.png` | Pizza entera vista desde arriba, sin fondo | Úsala | Foto libre de Unsplash **vista desde arriba**, recortada en círculo con CSS (`rounded-full object-cover`): así parece sin fondo |
| `pizza-base.png` | Pizza solo con salsa y queso, sin fondo | Úsala | Foto de una pizza de queso vista desde arriba, recortada en círculo. Si no encuentras una buena, **dibújala en SVG** (masa, salsa y queso) |
| `topping-*.png` (10 ingredientes) | Una sola unidad de cada ingrediente, sin fondo | Úsala | **Dibuja un SVG simple** por ingrediente (ej. pepperoni = círculo rojo con puntos más oscuros; pimentón verde = tira curva verde; albahaca = hoja verde con su nervio central) |
| `logo-don-queso-black.svg` · `logo-don-queso-white.svg` · `logo-don-queso-blackwhite.svg` | Solo el **ícono** del logo (porción de pizza con bigote), sin texto, con fondo transparente | Úsalos para armar el logo (ver abajo) | Dibuja tú el ícono en SVG con la misma idea |

> [!NOTE]
> **La extensión no importa:** `portada-desktop.jpg`, `.png` o `.webp` valen igual. Lo que cuenta es el nombre.

### Cómo se arma el logo

El generador de imágenes **solo hace el ícono**; el texto lo pones tú en código (las IAs de imágenes suelen escribir mal las letras).

| Versión | Archivo | Dónde se usa |
|---|---|---|
| **Negro** | `logo-don-queso-black.svg` + "Don Queso" en Fraunces, texto oscuro | Encabezado en tema claro |
| **Blanco** | `logo-don-queso-white.svg` + "Don Queso" en `#FAFAF9` | Encabezado en tema oscuro, menú lateral del panel y sobre la portada |
| **Sticker** (relleno blanco, líneas negras) | `logo-don-queso-blackwhite.svg` | Favicon, ícono del celular (180 px) y la imagen para compartir: se ve bien sobre cualquier fondo |

Los logos son **SVG** (vectores): se copian tal cual, sin convertir a WebP, y se ven nítidos en cualquier tamaño. El favicon se genera desde la versión `blackwhite`.

Guarda las versiones en `src/assets/logo/` y úsalas desde un componente `Logo.astro` con la variante como prop.

### Imágenes extra (opcionales, mejoran el sitio)

| Archivo | Dónde se usa | Si no existe |
|---|---|---|
| `tabla-madera.png` | Debajo de la pizza en el armador, como si estuviera servida | Sin tabla: un círculo suave con sombra (CSS) |
| `decoracion-ingredientes.png` | Detalle en una esquina de "Arma tu pizza" o "Cómo pedir" | Sin decoración |
| `caja-vacia.png` | Carrito vacío y página 404 ("Esta pizza no existe") | Ícono grande de Lucide (`pizza` o `shopping-bag`) |
| `compartir.jpg` (1200×630) | Vista previa al compartir el enlace por WhatsApp o Facebook | Créala tú con `sharp`: la portada de computadora + el logo encima |

### Sello de Netlify
En el plan gratis, Netlify muestra un sello "Powered by Netlify" fijo abajo a la derecha (unos 200 × 64 px). Nada importante va debajo: el botón de WhatsApp deja libre ese espacio y los avisos salen arriba. Solo se quita con un plan pagado.

### Íconos
Los íconos (tamaños, ingredientes en botones, pasos de "Cómo pedir", panel) **no son imágenes**: se hacen en código con Lucide o con los SVG del plan B.
Lucide no trae logos de marcas: los de Instagram, Facebook y TikTok son SVG de trazo (mismo estilo que Lucide, basados en Tabler Icons, licencia MIT) en `components/ui/SocialIcon.astro`.

### Reglas

1. **Revisa la carpeta al empezar** y dime en una tabla qué encontraste y qué vas a reemplazar.
2. **Consistencia antes que completitud:** si de un grupo faltan algunas (ej. hay 6 ingredientes de 10), usa el plan B para **todo el grupo**, para que no se mezclen estilos. Avísame cuáles faltaron.
3. ✅ **Revisa la imagen antes de usarla:** si tiene fondo blanco, texto o marca de agua, o no se ve desde arriba, trátala como faltante y dímelo.
4. **Fotos de Unsplash:** búscalas en unsplash.com con el navegador (filtro `?license=free`) y descárgalas de `images.unsplash.com/photo-…?w=1600&q=85&fm=jpg`. Anota el autor en `CREDITOS.md`.
5. **Conversión:** todo pasa a **WebP** (máximo 1600 px, calidad 80) con `sharp` y se guarda en `src/assets/`. El original de `imagenes/` **no se borra** (es mío) y la carpeta va en `.gitignore`.
6. **Reemplazo después:** si más tarde dejo una imagen nueva en `imagenes/` y digo "actualiza las imágenes", la cambias sin tocar nada más.
7. Las imágenes sin fondo deben verse bien en **ambos temas**. Si un borde claro se nota sobre el fondo oscuro, agrega una sombra suave con CSS (`drop-shadow`).

### Cómo se usan los ingredientes en el armador

Cada ingrediente se dibuja como **varias copias de la misma unidad** (ej. 8 rodajas de pepperoni) en posiciones fijas por ingrediente, cada una con un giro distinto y un tamaño cercano al 10 % del diámetro de la pizza. El mismo archivo sirve de ícono en el botón del ingrediente.
