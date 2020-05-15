# Conda

## Instalación de miniconda

https://docs.conda.io/en/latest/miniconda.html

https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/

[Instalación de miniconda](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)



[Link de descarga]()

Localizaciónde instalación /home/johnny/miniconda3

Ésta instalación afecta directamente al bashrc local
recomiendo revisar el estado y eliminar duplicaciones

```bash
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/johnny/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/johnny/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/home/johnny/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/home/johnny/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```
Agregar y revisar imagen

Actualizar conda

conda update -n base -c defaults conda

[Manejo de entorno](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html#managing-environments)

conda create --name fpga

Activar el entorno

conda activate fpga

Instalando paquetes

[Canal de timvideos](https://anaconda.org/timvideos/repo/installers)

conda install --channel "TimVideos" nextpnr-ecp5

yosys -V

nextpnr-ecp5 -V

Instalar toolchain

conda install --channel "TimVideos" toolchain-riscv32-linux-musl

conda install -c litex-hub gcc-riscv32-elf-newlib

