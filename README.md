# GXFRE | Calendario de streams

Calendario interactivo hecho para mi primer cliente, el streamer **GXFRE**. Él publica sus próximos directos, fotos y encuestas, y su comunidad puede ver la cartelera, votar y enviarle sugerencias.

**Demo:** https://calendario-gxfre.vercel.app


## Qué hace

- Calendario con los próximos directos y eventos especiales.
- El cliente sube eventos, fotos y encuestas desde un acceso protegido con login.
- Los usuarios reaccionan con encuestas y votaciones.
- Apartado de sugerencias: llegan automáticamente al correo del cliente.
- Animaciones con Framer Motion y escena 3D con Spline.
- SEO y vista previa al compartir en WhatsApp y redes (Open Graph).

## Tecnologías

- Next.js 16 (App Router), React 19 y TypeScript
- Supabase (datos y almacenamiento)
- NextAuth y bcrypt (autenticación)
- Resend (envío de emails)
- Tailwind CSS 4 y Framer Motion
- Cropper.js para recortar imágenes
- Desplegado en Vercel

## Ejecutarlo en local

Necesitas Node.js y tu propio proyecto de Supabase.

```bash
git clone https://github.com/aaitorvalido/Calendario-Gxfre.git
cd Calendario-Gxfre
npm install
```

Crea un archivo `.env.local` :

```
NEXT_PUBLIC_SUPABASE_URL=tu_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_clave_anon
NEXTAUTH_SECRET=una_cadena_aleatoria
NEXTAUTH_URL=http://localhost:3000
RESEND_API_KEY=tu_clave_de_resend
```

Y arranca:

```bash
npm run dev
```

Abre http://localhost:3000.

## Licencia

Copyright (c) 2026 Aitor Valido González. Todos los derechos reservados.
El código se publica para consulta y portafolio. No se permite copiarlo ni reutilizarlo sin permiso por escrito. Más detalles en el archivo [LICENSE](LICENSE).

## Autor

Aitor Valido González, estudiante de 2º DAM.
- GitHub: [@aaitorvalido](https://github.com/aaitorvalido)
- Portafolio: https://portafolio-eta-cyan-73.vercel.app
