# Creativo Soluciones — publicación V52

Sitio estático. No requiere npm, Python en el servidor ni Cloudflare Tunnel. Subir el contenido de este paquete a la raíz del repositorio (index.html, assets/, CNAME, .nojekyll, robots.txt, sitemap.xml y este README). Conservar la carpeta assets completa.

## Antes de publicar
- Revisar que las capturas, el video, los logos y fotos estén autorizados para uso público y no contengan datos personales, institucionales o comerciales confidenciales. El repositorio público expone también los archivos aunque no estén visibles en móvil.
- GitHub Pages restringe el uso como alojamiento de negocios en línea o sitios orientados principalmente a transacciones comerciales/SaaS. Consultar https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits . Para una web comercial, Cloudflare Pages es una alternativa de alojamiento estático a evaluar (este mismo contenido sirve).
- Se conservan fuentes de Google Fonts y logos de Devicon vía jsDelivr. El sitio usa enlaces a redes y WhatsApp; no hay formulario ni newsletter.

## GitHub Pages
1. Crear o usar un repositorio dedicado (ej. creativo-soluciones), público si se utiliza GitHub Free. No inicializar con README si se va a usar git desde una carpeta nueva.
2. Subir el contenido del ZIP descomprimido a la raíz de main y hacer commit.
3. Verificar el dominio en Settings de la cuenta GitHub > Pages > Add a domain; crear el TXT exacto que GitHub muestra en Cloudflare y verificar. Conservar ese TXT.
4. En Settings del repositorio > Pages, elegir Deploy from a branch > main > /(root) > Save. En Custom domain ingresar creativosoluciones.com.ar (CNAME ya incluido).
5. En Cloudflare > creativosoluciones.com.ar > DNS > Records, configurar únicamente @ y www. Eliminar o reemplazar registros conflictivos de esos nombres, previa revisión y respaldo. No tocar los subdominios existentes, MX ni TXT de correo/verificación.

| Tipo | Nombre | Destino | Proxy |
|---|---|---|---|
| A | @ | 185.199.108.153 | DNS only |
| A | @ | 185.199.109.153 | DNS only |
| A | @ | 185.199.110.153 | DNS only |
| A | @ | 185.199.111.153 | DNS only |
| CNAME | www | TU-USUARIO.github.io | DNS only |

El destino de www debe ser el usuario/organización real dueño del repositorio, sin https ni /nombre-repositorio. TTL Auto. Si existen AAAA conflictivos en @, sustituirlos por los oficiales o retirarlos. No cambiar nameservers si Cloudflare ya administra la zona.

6. Esperar a que GitHub muestre DNS check successful y habilitar Enforce HTTPS cuando se pueda. Probar https://creativosoluciones.com.ar y https://www.creativosoluciones.com.ar.
7. Verificar enlaces, capturas y video; probar también Safari en un iPhone físico. Configurar Google Search Console para enviar sitemap.xml si se desea.

## Prueba local (PowerShell)
Desde la carpeta que contiene index.html: `python -m http.server 8000` y abrir http://localhost:8000 . No necesita servidor en producción.

Docs: https://docs.github.com/es/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
