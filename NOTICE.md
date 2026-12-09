# NOTICE

DirtRoad es una obra derivada de OsmAnd.

    OsmAnd – OSM Automated Navigation Directions
    Copyright © 2010–2026 OsmAnd BV (Amstelveen, Netherlands) y colaboradores.
    https://github.com/osmandapp/OsmAnd

Las modificaciones de DirtRoad son Copyright © 2026 Silvio Depetri y se
distribuyen bajo la misma licencia GPLv3 que el código original
(GNU General Public License, versión 3 o posterior). El texto completo y las
excepciones de licencia de OsmAnd se mantienen sin cambios en [LICENSE](LICENSE).

## Licencias que se heredan de OsmAnd

- **Código fuente:** GPLv3.
- **Arte y diseño UI/UX** (por ejemplo `OsmAnd/res`): CC-BY-NC-ND 4.0. Según
  OsmAnd, publicar aplicaciones que usen su UI/UX en Google Play, Amazon o App
  Store requiere su permiso escrito.
- **Archivos de voz generados:** licencia propietaria de OsmAnd.
- **Bibliotecas y recursos de terceros:** cada uno con su licencia, listados en
  [LICENSE](LICENSE).
- **Datos de mapas:** © colaboradores de OpenStreetMap, ODbL.

## Marca

"OsmAnd" y su logo son marcas de OsmAnd BV. DirtRoad no usa esa marca como
nombre ni como identidad de la aplicación y no está afiliado a OsmAnd BV.

## Modificaciones respecto de OsmAnd

Base: rama `r5.5`, commit `1823834ed50966f8760f431079914147e26f9dfa`.

- Documentación de licencia, créditos y origen (README.md, NOTICE.md).
- Flavor de compilación `dirtroad` (`OsmAnd/build.gradle`,
  `OsmAnd/AndroidManifest-dirtroad.xml`) con nombre "DirtRoad" y
  `applicationId` `io.github.sdepetri.dirtroad`. Al no usar el paquete de la
  versión gratuita de OsmAnd, no se aplica el límite de descargas de mapas.
- Ícono propio de la app (`OsmAnd/res-dirtroad`), compartido con el proyecto
  DirtTrail, que reemplaza el recurso `icon` de OsmAnd en el flavor `dirtroad`.
- Workflow de GitHub Actions `build-dirtroad-apk.yml` para compilar el APK de debug.
