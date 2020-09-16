# Zephyr O.S.

[Proceso de Instalación de Zephyr](https://docs.zephyrproject.org/latest/getting_started/index.html#getting-started-guide)

## 1. Configuración de variables de entorno

|var|Uso|
|---|---|
|ZEPHYR_BASE|Se refiere al lugar donde se encuentra instalado el proyecto zephyr|
|ZEPHYR_SDK_INSTALL_DIR|Indica explícitamente la ruta del toolchain de zephyr (el cual tiene el toolchain para cross-compilar para diferentes plataformas)|
|ZEPHYR_TOOLCHAIN_VARIANT|Se usa para indicar queremos usar el SDK ofrecido por zephyr o usaremos nuestro propio cross-compilador|
|CROSS_COMPILE|Si en ZEPHYR_TOOLCHAIN_VARIANT se indica como variante **cross-compile** deberá indicar la ruta del cross-compilador a usar|

### 1.1 Ejemplos de configuración de variables de entorno

**Nota**: El cross-comnpilador debe estar instalado en el equipo y debe concerse la ruta

#### 1.1.1 Ejemplo de configuración donde se usa un cross-compilador externo para riscv32

**Nota 2**: Usando una configuración similar a la de los siguientes ejemplos, su proyecto (sus archivos fuentes) puede estar ubicado por fuera del `.../zephyrproject/zephyr/` y aún así podrá ser compilado.

```bash
export ZEPHYR_BASE=~/zephyrproject/zephyr
export ZEPHYR_TOOLCHAIN_VARIANT=cross-compile
export CROSS_COMPILE=~/miniconda3/envs/fpga/bin/riscv32-elf-
export CROSS_COMPILE=~/miniconda3/envs/fpga/bin/riscv32-unknown-elf-
```
**Nota**: con la anterior configuración, su proyecto puede estar ubicado por fuera del `.../zephyrproject/zephyr/` y aún así podrá ser compilado.