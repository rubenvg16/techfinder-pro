<p>
  <a href="https://techfinder-pro.vercel.app"><img src="./docs/readme/hero.svg" width="100%" alt="TechFinder Pro. Compara precios en una sola búsqueda."></a>
</p>

**Buscador que compara precios de productos tecnológicos.** Consulta varias tiendas a la vez y reúne los resultados en una sola lista, con el más barato señalado.

`Next.js 14` `React 18` `TypeScript` `Supabase` `Upstash Redis` `Vitest` `Playwright`

**[Probar TechFinder Pro](https://techfinder-pro.vercel.app)** · [Qué incluye](#qué-incluye) · [Cómo funciona](#cómo-funciona) · [Instalación](#instalación) · [API](#api)

## Qué incluye

<p>
  <img src="./docs/readme/resultados.webp" width="100%" alt="Resultados de una búsqueda de auriculares, con filtros por tienda y precio y la etiqueta Best price en el más barato.">
</p>

- **Búsqueda en varias tiendas.** eBay y Google Shopping, más dos catálogos de prueba para usarlo sin claves
- **Filtros y orden.** Por tienda, precio mínimo y precio máximo
- **Mejor precio a la vista.** El más barato lleva su propia etiqueta
- **Favoritos.** Cada cuenta guarda los productos que le interesan
- **Búsquedas recientes.** Se guardan en el navegador para repetirlas

<sub>La captura usa productos inventados.</sub>

## Cómo funciona

<p>
  <img src="./docs/readme/busqueda.svg" width="100%" alt="Una búsqueda consulta eBay, Google Shopping y dos catálogos de prueba a la vez y reúne los precios. Si ya se ha buscado, Redis responde sin repetir la consulta.">
</p>

**Decisiones técnicas**

- **Las tiendas se consultan en paralelo.** Si una falla, se muestran los resultados de las demás.
- **Caché de diez minutos.** Repetir una búsqueda no vuelve a gastar llamadas a las tiendas. Si Redis no responde, la búsqueda sigue adelante.
- **Sin duplicados.** Los productos con la misma tienda, título y precio aparecen una sola vez.
- **Las claves se quedan en el servidor.** El navegador solo habla con las rutas API de Next.js.

### Alertas de precio

La API ya sabe revisar las alertas y avisar por correo:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Activa: se crea la alerta
    Activa --> Revisión: llamada programada
    Revisión --> Activa: el precio no ha bajado
    Revisión --> Avisada: está por debajo del objetivo
    Avisada --> [*]: correo enviado
```

## Estado del proyecto

- [x] Búsqueda, filtros, caché y favoritos
- [x] Revisión de alertas y correo de aviso en el servidor
- [ ] Crear alertas a partir de los productos guardados
- [ ] Programar la revisión de alertas
- [ ] Rellenar el historial de precios de cada producto

## Instalación

Necesitas Node.js 18.17 o superior y un proyecto de [Supabase](https://supabase.com). El resto de servicios son opcionales.

1. Clona el proyecto e instala las dependencias:

   ```sh
   git clone https://github.com/rubenvg16/techfinder-pro.git
   cd techfinder-pro
   npm ci
   ```

2. Crea un archivo `.env.local` en la raíz:

   ```ini
   NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=tu-clave-publica
   SUPABASE_SERVICE_ROLE_KEY=tu-clave-de-servicio
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=una-clave-larga-y-aleatoria
   ```

3. Ejecuta [`SUPABASE_TABLES.sql`](SUPABASE_TABLES.sql) en el editor SQL de Supabase.

4. Arranca la aplicación y abre `http://localhost:3000`:

   ```sh
   npm run dev
   ```

**Servicios opcionales**

| Variables | Qué activan |
| --- | --- |
| `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET` | Resultados de eBay |
| `SERPER_API_KEY` | Resultados de Google Shopping |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Caché de búsquedas |
| `RESEND_API_KEY`, `NEXT_PUBLIC_BASE_URL` | Correos de las alertas |
| `CRON_SECRET` | Acceso a la revisión de alertas |

La [guía de configuración](SETUP.md) (en inglés) explica cómo conseguir cada clave. Las alertas necesitan además [estas tablas](docs/base-de-datos.md).

## API

| Ruta | Para qué sirve |
| --- | --- |
| `GET /api/search?q=` | Busca en todas las tiendas (hasta 200 caracteres) |
| `GET`, `DELETE /api/favorites` | Favoritos de la cuenta |
| `POST /api/products/save` | Guarda un producto en favoritos |
| `GET`, `POST`, `DELETE /api/alerts` | Alertas de precio de la cuenta |
| `GET /api/cron/check-alerts` | Revisa las alertas; exige `Authorization: Bearer` con `CRON_SECRET` |

## Tests

```sh
npm run test:run   # unitarios, con Vitest
npm run test:e2e   # de principio a fin, con Playwright
```

## Estructura

```text
src/app/         Páginas y rutas API
src/components/  Interfaz
src/hooks/       Sesión, búsqueda y alertas
src/lib/         Tiendas, caché, correo y Supabase
e2e/             Tests con Playwright
```

---

Hecho por [Rubén Villarrubia](https://github.com/rubenvg16).
