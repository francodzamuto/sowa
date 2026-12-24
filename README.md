# SOWA

Tienda online Next.js con catálogo público y administración privada en /admin.

## Configuración
1. Ejecutar `supabase/schema.sql` en el SQL Editor del proyecto Supabase.
2. En Vercel configurar `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_USER`, `ADMIN_PASSWORD` y `ADMIN_SECRET`.
3. Hacer deploy desde la rama `main`.

Las claves de servicio y credenciales de administración son secretas: nunca usar el prefijo `NEXT_PUBLIC_` ni compartirlas.

El catálogo público muestra solo productos activos. Los pedidos se registran en Supabase y se gestionan desde `/admin`. La integración de Mercado Pago queda para una siguiente etapa.
