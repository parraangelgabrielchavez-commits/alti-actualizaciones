# ALTI: instaladores y actualizaciones

Aquí se publican los instaladores de **ALTI, tu asistente contable**. El código de ALTI está en un repositorio
privado; aquí solo están los instaladores, que no llevan claves ni datos.

## Instalar ALTI por primera vez

1. Entra a **[Releases](https://github.com/parraangelgabrielchavez-commits/alti-actualizaciones/releases/latest)**.
2. Descarga **`ALTI-Asistente-Contable-Setup-<versión>.exe`** y ábrelo.
3. Si Windows muestra "Windows protegió su PC": **Más información** → **Ejecutar de todas formas**. Aparece porque
   el programa no tiene firma digital.

Desde ahí no hay que descargar nada más: ALTI revisa este repositorio, baja solo cada versión nueva y te avisa
con el botón **Actualizar**. Tus empresas, documentos y conversaciones se conservan.

## Cómo se publica una versión

No se sube nada a mano. Cuando se marca una versión en el proyecto de ALTI (por ejemplo `v0.4.0`), GitHub:

1. revisa que la etiqueta coincida con la versión del programa,
2. corre las pruebas,
3. arma el instalador en Windows,
4. y lo publica aquí como un *Release* con `latest.yml`, que es lo que ALTI consulta para saber si hay versión nueva.

> No borres ni edites a mano los archivos `latest.yml`, `*.exe` o `*.blockmap` de un Release: ALTI los usa para
> comprobar que la descarga está completa antes de instalarla.
