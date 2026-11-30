# MALA — landing page mobile-first

## Vista previa
Abre `index.html` en un navegador. Mantén la carpeta `assets` junto al HTML.

## Configurar SoundCloud
En `index.html`, busca `SOUNDCLOUD_EMBED_URL` y pega únicamente el valor `src` del iframe que SoundCloud genera en Compartir > Insertar. El código valida que sea HTTPS y del dominio oficial `w.soundcloud.com`.

## Configurar enlaces
Los botones ya tienen enlaces provisionales a las páginas principales de Spotify, Apple Music, YouTube Music, Instagram y TikTok. Sustitúyelos por las URLs oficiales de MALA en cada atributo `href`.

## Personalización
- Color principal: `--blue`
- Verde lima: `--lime`
- Tipografía: Silkscreen desde Google Fonts
- Animación del lema: `ticker-scroll` (22 segundos por ciclo)

La página no utiliza frameworks ni librerías JavaScript externas. SoundCloud y Google Fonts son los únicos servicios externos integrados.
