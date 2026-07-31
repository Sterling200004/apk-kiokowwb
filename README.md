# GALGOSOLL App — releases del APK del kiosco

Este repositorio **solo aloja las versiones publicadas** del APK que corre en los
Holabox (proyección de Galgos Pregrabados). No contiene el código fuente.

## Para qué sirve

Las herramientas de actualización consultan aquí la última versión publicada:

- **SOLLBOX Control** (la app de PC) mira la release más reciente, descarga el
  APK a `Escritorio\APKs` e instala en el equipo por adb.
- El mismo flujo se dispara desde el dashboard del Android Monitor.

## Cómo se publica una versión

1. Compilar firmado con la llave de release:
   `./gradlew :app:assembleRelease`
2. Copiar el APK a `Descargas\Versiones\kiosko-vN.apk`.
3. Crear la release con la etiqueta igual al `versionName` del APK:

```
gh release create v3.6 "C:\Users\HP\Downloads\Versiones\kiosko-v16.apk" \
  --repo Sterling200004/apk-kiokowwb \
  --title "GALGOSOLL App 3.6" --notes "..."
```

> La **etiqueta debe ser `v` + el versionName** (v3.6, v3.7, …). Las
> herramientas comparan esa etiqueta con la versión instalada en el equipo para
> saber si hay algo nuevo, así que si no coincide, no detectarán la
> actualización.

Firmar **siempre con la misma llave de release**: así el APK se instala encima
sin desinstalar, y el equipo conserva su configuración y su identidad.
