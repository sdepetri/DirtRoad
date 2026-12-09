# DirtRoad

DirtRoad es una aplicación de mapas y navegación offline basada en
[OsmAnd](https://github.com/osmandapp/OsmAnd), orientada a rutas de tierra y
viajes en moto.

Es un derivado independiente del código fuente de OsmAnd. **No es un producto
oficial de OsmAnd ni está afiliado, respaldado o patrocinado por OsmAnd BV.**
"OsmAnd" es una marca de OsmAnd BV y se menciona aquí sólo para indicar el
origen del código.

## Diferencias con OsmAnd

- Sin límite en la cantidad de mapas offline que se pueden descargar e instalar.
- Nombre y `applicationId` propios (`io.github.sdepetri.dirtroad`), para poder
  instalarse junto a OsmAnd sin conflictos.
- Ícono de la app propio.
- Pendiente: reemplazar el resto del arte de OsmAnd (splash, íconos internos);
  hoy se usa sólo para instalación local.

## Compilar

El APK de debug se compila con GitHub Actions: en la pestaña *Actions*, ejecutar
**Build DirtRoad debug apk** y descargar el artefacto `dirtroad-debug-apk`.

Localmente (JDK 17 y Android SDK, con los repos de recursos de OsmAnd clonados
al lado, como en el workflow):

    ./gradlew assembleDirtroadLegacyArm64Debug

Los cambios respecto del código original se registran en el historial de git a
partir del commit de importación, y se resumen en [NOTICE.md](NOTICE.md).

## Origen del código

El commit inicial de este repositorio es una copia sin modificaciones de:

- Repositorio: https://github.com/osmandapp/OsmAnd
- Rama: `r5.5`
- Commit: `1823834ed50966f8760f431079914147e26f9dfa` (2026-12-08)

El README original de OsmAnd se conserva en [README.OsmAnd.md](README.OsmAnd.md).

## Licencia y créditos

- El código se distribuye bajo **GPLv3**, igual que OsmAnd. Ver [LICENSE](LICENSE).
- Copyright © 2010–2026 OsmAnd BV y sus colaboradores (ver [AUTHORS.md](AUTHORS.md)).
- El arte y el diseño de UI/UX de OsmAnd están bajo **CC-BY-NC-ND 4.0** y
  algunos recursos tienen licencias propias de terceros; todo eso se detalla en
  [LICENSE](LICENSE) y [NOTICE.md](NOTICE.md).
- Los datos de mapas provienen de © colaboradores de
  [OpenStreetMap](https://www.openstreetmap.org/copyright), bajo ODbL.

Gracias al equipo y a la comunidad de OsmAnd por su trabajo.
