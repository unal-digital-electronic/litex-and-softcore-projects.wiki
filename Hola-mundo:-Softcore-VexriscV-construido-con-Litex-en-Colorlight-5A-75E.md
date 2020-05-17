En éste ejemplo se encenderá el led de usuario de la placa Colorlight 5A-75E por medio de tokens enviados por el puerto serial; ledon y ledoff.

El gateware (emulación del hardware) consta de un softcore (vexriscv) el cual es contruido con LiteX y sintetizado con herramientas libres como yosis y nextpnr, mientras que el firmware + bios de LiteX es cross-compilado con el compilador de riscv.

Tanto la imagen del gateware y de la bios son cargados por openocd a la fpga, mientras que el firmware es cargado (para éste ejemplo) por el puerto serial; ésto hace que en la creación de proyectos se pueda desarrollar el firmware (programa del softcore) y probarlo de manera independiente sin necesidad de volver a sintetizar el hardware (gateware) 
