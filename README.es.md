# Página de música meteorológica (Open‑Meteo)

[中文](README.md) | [English](README.en.md) | [Français](README.fr.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

Una página estática sencilla que utiliza datos meteorológicos de Open‑Meteo.
La página cambia la imagen de fondo según el clima actual (soleado/nublado/lluvioso/nevado/noche) y muestra temperatura/humedad/velocidad del viento, con un reproductor de música integrado.

## Cómo ejecutar

### 1) Abrir `index.html` directamente
Haz doble clic en `index.html` en el explorador de archivos (si tu navegador permite acceso a archivos locales).

### 2) Usar un servidor local (recomendado)
Desde la raíz del proyecto ejecuta:

```powershell
python -m http.server 8000
```

Luego visita:

```
http://localhost:8000
```

## Archivos

- `index.html`: Página principal
- `api.txt`: Datos de ejemplo locales (para pruebas sin conexión)
- `wallhaven-*.jpg/png`: Imágenes de fondo (una por tema meteorológico)

## Créditos de imágenes

Las imágenes de fondo son de wallhaven.cc (`wallhaven-*.jpg/png`); sigue sus términos de uso o reemplázalas.

## Fuente de la música

El reproductor integrado usa un enlace externo a NetEase Cloud Music (music.163.com); respeta los derechos de autor y las condiciones.

## Notas

- Los datos meteorológicos provienen de Open‑Meteo (sin clave API requerida).
- La página obtiene datos en tiempo real y cambia el tema según la temperatura/humedad/hora.
