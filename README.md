# KelatosAi — web para Vercel

Marca y logotipo propuestos; comprueba disponibilidad comercial y de dominio antes de utilizarlos.

## Despliegue
Importa este proyecto en Vercel (raíz del proyecto: carpeta que contiene index.html). Framework preset: Other.

## Variables de entorno
SMTP_HOST, SMTP_PORT, SMTP_SECURE, SMTP_USER, SMTP_PASS y CONTACT_EMAIL (por ejemplo soporte@kelatos.com). Configura sus valores en Vercel; nunca guardes contraseñas en el repositorio.

## Referencias reutilizadas
El formulario POST /api/contacto, los enlaces de WhatsApp, teléfono, Cal.com, política de privacidad, YouTube y el webhook de n8n provienen de la plantilla aportada. No se ha reutilizado su diseño.

## Antes de publicar
Confirma nombre y dominio, que el webhook de n8n está autorizado para esta nueva web y que el destino SMTP es el deseado. No se ha añadido Google Analytics porque no se proporcionó ID. La barra de cookies guarda la preferencia, pero no instala analítica. Verifica políticas de privacidad y condiciones comerciales.

## Blog (/blog)
- Los artículos NO viven en este repositorio: los genera y publica el agente SEO de Kelatos (Agentes V2 → organización «KelatosAi», clave kelatosai) y se leen en vivo de la API pública de Kelatos, sin token: https://db.affirmatechnology.com/kelatos-api/publico/blog?org=kelatosai
- api/blog.js + lib/blog.js generan /blog y /blog/<slug> en el servidor, copiando cabecera, pie, WhatsApp, cookies y chat de index.html.
- api/sitemap.js genera /sitemap.xml (se eliminó el sitemap.xml estático).
- Estilos en assets/blog.css. Enlace «Blog» en el menú y en el pie.
- assets/main.js: el envío del formulario solo se engancha si existe (#contact-form), para que el resto del script funcione en el blog.
