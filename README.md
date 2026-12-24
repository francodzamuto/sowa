# SOWA

Tienda Next.js con admin en /admin.

## Puesta en marcha
1. En Supabase: SQL Editor, pegar supabase/schema.sql y ejecutar.
2. En Vercel: importar este repositorio de GitHub.
3. En Vercel > Settings > Environment Variables cargar las variables de .env.example:
   - NEXT_PUBLIC_SUPABASE_URL y NEXT_PUBLIC_SUPABASE_ANON_KEY: Supabase > Project Settings > API
   - SUPABASE_SERVICE_ROLE_KEY: misma pantalla, clave secreta, nunca compartir
   - ADMIN_USER y ADMIN_PASSWORD: el usuario y clave que elijas para /admin
   - ADMIN_SECRET: una frase larga y aleatoria inventada por vos
   - MERCADOPAGO_ACCESS_TOKEN: cuando se active Mercado Pago
4. Deploy. La tienda queda en el dominio de Vercel y el admin en /admin.
5. Dominio propio: Vercel > Settings > Domains > agregar sowa.com.ar y seguir las instrucciones DNS.
