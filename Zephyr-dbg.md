# Depurar con Qemu-Riscv32 y GDB

## Compilar para Riscv32

![proceso de compilacion](https://github.com/unal-digital-electronic/litex-and-softcore-projects/blob/dev-tools/synthesis-compilation-and-programming-tools/zephyr/docs/zephyr-compile/zephyr-riscv-compile.png)

## GDB-Quemu Riscv32

### DDD

```bash
ddd --debugger "~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb -ex 'target remote localhost:1234' ./zephyr/zephyr.elf"
```
Sin python:
```bash
ddd --debugger "~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb-no-py -ex 'target remote localhost:1234' ./zephyr/zephyr.elf"
```

### gdbgui

```bash
gdbgui --gdb ~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb --gdb-args='-ex "target remote localhost:1234" ./zephyr/zephyr.elf'
```
Sin python:
```bash
gdbgui --gdb ~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb-no-py --gdb-args='-ex "target remote localhost:1234" ./zephyr/zephyr.elf'
```



