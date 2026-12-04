# RELACIONAL DE INVENTARIOS · VENEJUGOS 2015

Dashboard estático para conciliar inventarios de **Módulo B** y **MobilVendor**, con la estética visual de NEXUS.

## Contenido

Todos los archivos están en la raíz del ZIP, sin carpetas internas:

- `index.html`: interfaz del dashboard.
- `styles.css`: estilos visuales responsive.
- `app.js`: lógica de conciliación, auditoría, importación y exportación.
- `dataset.json`: datos iniciales extraídos de los dos reportes entregados.
- `bricolage.woff2`: tipografía utilizada por la referencia NEXUS.

## Publicación en GitHub Pages

1. Crea o abre el repositorio donde alojarás el dashboard.
2. Sube todos los archivos de este ZIP directamente a la raíz del repositorio.
3. En GitHub entra en **Settings → Pages**.
4. Selecciona la rama `main` y la carpeta `/ (root)` y guarda.
5. Abre la URL que GitHub Pages indique. No requiere compilación ni servidor propio.

Las dependencias SheetJS y jsPDF se cargan desde jsDelivr para leer Excel y generar los archivos descargables. La primera carga y las funciones de importación/exportación requieren conexión a internet.

## Reglas operativas incluidas

- Módulo B: la columna `stock` se interpreta como unidades, según la instrucción operativa recibida.
- MobilVendor: la columna `Inventario` es la existencia base.
- MobilVendor `UNI`: se interpreta directamente como unidades.
- MobilVendor `DIS`: se multiplica por el número de unidades identificable en el nombre o presentación (por ejemplo `12 UND`, `24 X 240G`, `6 X 200ML`). Si no se identifica un factor fiable, queda pendiente de auditoría y puede definirse manualmente.
- Otras unidades (por ejemplo `CAJ` y `KG.`) no se convierten automáticamente.
- Las coincidencias exactas se proponen como confirmadas cuando la unidad puede normalizarse. Las coincidencias aproximadas requieren revisión manual.
- El retorno no suma relaciones pendientes. El Excel incluye hojas de inventario general, auditoría y ambos orígenes.

## Carga de nuevos reportes

Usa los dos paneles superiores para cargar un Excel de Módulo B y otro de MobilVendor. El importador de Módulo B espera columnas como `producto` y `stock`. El de MobilVendor busca las cabeceras `Artículo (Nombre)`, `Unidad de inventario` e `Inventario` (puede existir información previa a la fila de cabeceras).

## GitHub API

El panel GitHub permite publicar el dataset conciliado mediante GitHub Contents API. Se requiere propietario, repositorio, rama, ruta y un token personal con permisos mínimos necesarios para escribir contenido en ese repositorio.

**Advertencia:** en un sitio estático, cualquier token introducido en el navegador puede ser inspeccionado por quien controle ese navegador. El token no está incluido en estos archivos ni se publica en el dataset, pero el almacenamiento local no lo convierte en secreto. Para un entorno productivo multiusuario, se recomienda sustituir la escritura directa desde navegador por un backend o GitHub Actions con secretos.

## Nota sobre el reporte de referencia

El diseño de la hoja `INVENTARIO GENERAL` sigue las columnas del PDF de referencia: Módulo, Código, Productos, Unidad, Stock, Precio, Unidad de Negocio y Sublinea. Los datos y los criterios de conversión se mantienen trazables en la hoja `AUDITORIA`.
