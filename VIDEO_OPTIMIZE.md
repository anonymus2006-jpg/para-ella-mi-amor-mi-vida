Recomendaciones para optimizar `hasta la raiz.mp4`

Usa `ffmpeg` para crear una versión web-optimizada (H.264 + AAC). Ejemplos:

1) Versión balanceada (720p):

ffmpeg -i "hasta la raiz.mp4" -c:v libx264 -preset slow -crf 23 -c:a aac -b:a 128k -movflags +faststart -vf "scale='min(1280,iw)':'min(720,ih)':force_original_aspect_ratio=decrease" hasta_la_raiz_720.mp4

2) Versión ligera (480p) — para móviles:

ffmpeg -i "hasta la raiz.mp4" -c:v libx264 -preset faster -crf 28 -c:a aac -b:a 96k -movflags +faststart -vf "scale='min(854,iw)':'min(480,ih)':force_original_aspect_ratio=decrease" hasta_la_raiz_480.mp4

3) Crear WebM (opcional) para navegadores que prefieren VP9/AV1:

ffmpeg -i "hasta la raiz.mp4" -c:v libvpx-vp9 -b:v 0 -crf 32 -c:a libopus hasta_la_raiz.webm

Notas:
- `-movflags +faststart` permite reproducción progresiva desde servidores HTTP.
- Ajusta `-crf` (calidad): 18-23 alta, 24-28 más compresión.
- Prueba los archivos resultantes en el navegador antes de desplegar.

Comando para ver información del video:
ffprobe -v error -show_format -show_streams "hasta la raiz.mp4"

Si quieres, puedo generar en el repo un pequeño script `optimize_video.bat` con los comandos adecuados (si tienes `ffmpeg` instalado localmente).
