# Zephyr O.S.

[Proceso de Instalación de Zephyr](https://docs.zephyrproject.org/latest/getting_started/index.html#getting-started-guide)

## Configuración de variables de entorno

* **ZEPHYR_BASE**: Se refiere al lugar donde se encuentra instalado el proyecto zephyr
* **ZEPHYR_SDK_INSTALL_DIR**: Indica explícitamente la ruta del toolchain de zephyr (el cual tiene el toolchain para cross-compilar para diferentes plataformas)
* **ZEPHYR_TOOLCHAIN_VARIANT**: Se usa para indicar queremos usar el SDK ofrecido por zephyr o usaremos nuestro propio cross-compilador.
* **CROSS_COMPILE**: Si en ZEPHYR_TOOLCHAIN_VARIANT se indica como variante **cross-compile** deberá indicar la ruta del cross-compilador a usar 