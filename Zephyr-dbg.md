# Depurar proyectos zephyr

## GDB-Quemu Riscv32

### DDD

```bash
ddd --debugger "~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb -ex 'target remote localhost:1234' ./zephyr/zephyr.elf"
```

```bash
ddd --debugger "~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb-no-py -ex 'target remote localhost:1234' ./zephyr/zephyr.elf"
```

### gdbgui

```bash
gdbgui --gdb ~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb --gdb-args='-ex "target remote localhost:1234" ./zephyr/zephyr.elf'
```
Sin python:
```bash
gdbgui --gdb ~/zephyr-sdk-0.11.3/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb-n-no-pyo-py --gdb-args='-ex "target remote localhost:1234" ./zephyr/zephyr.elf'
```



