# Checklist de Seguridad y Despliegue a Producción para Apps Creadas con IA (Vibecoding)

Lista de verificación práctica antes de abrir al público una aplicación creada con **Cursor, Lovable, Bolt, v0 o Claude**, evitando fugas de claves API, bases de datos abiertas y facturas inesperadas en cloud.

> Mantenido por [OnlineExpansions](https://onlineexpansions.com/) — [Despliegue Cloud de Apps con IA](https://onlineexpansions.com/despliegue-aplicaciones-ia-cloud/) y [Desarrollo Web en Alicante](https://onlineexpansions.com/desarrollo-web-alicante/).

---

## 1. Secretos y Variables de Entorno
- [ ] Ninguna API key (`sk-`, tokens de Supabase `service_role`, credenciales Stripe/SMTP) expuesta en el bundle frontend (`NEXT_PUBLIC_*`, `VITE_*`).
- [ ] Archivo `.env` incluido en `.gitignore` y rotado cualquier secreto subido por error al historial de Git.
- [ ] Todas las llamadas a LLMs o pasarelas de pago pasan por un endpoint backend autenticado.

## 2. Base de Datos y Control de Acceso
- [ ] **Row Level Security (RLS)** activado y probado en cada tabla (en Supabase/PostgreSQL) con usuarios distintos.
- [ ] Rate limiting en endpoints de autenticación y consumo de IA para evitar abuso de cuota por bots.
- [ ] Backups automáticos diarios verificados.

## 3. Dominio, HTTPS, SEO Base y Monitorización
- [ ] Redirección única `301` de `http://` y `www.` hacia el dominio canónico `https://`.
- [ ] Cabeceras de seguridad (`Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`).
- [ ] Alertas de coste configuradas (AWS Budgets / límites de gasto en proveedor LLM).
- [ ] `robots.txt`, `sitemap.xml` y Google Search Console verificados tras el lanzamiento.

---

## Recursos Relacionados

- [Servicio de Despliegue Cloud de Apps con IA a Producción Segura](https://onlineexpansions.com/despliegue-aplicaciones-ia-cloud/)
- [De Vibecoding a Producción Cloud: Guía Completa](https://onlineexpansions.com/de-vibecoding-a-produccion-cloud/)
- [Desarrollo Web en Alicante y Presupuesto](https://onlineexpansions.com/desarrollo-web-alicante/)

## Licencia

GPLv3 — Autor: Santiago Galán ([onlineexpansions.com](https://onlineexpansions.com)).
