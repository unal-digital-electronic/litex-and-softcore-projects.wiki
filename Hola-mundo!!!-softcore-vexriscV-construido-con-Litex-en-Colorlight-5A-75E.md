En éste ejemplo se encenderá el led de usuario de la placa Colorlight 5A-75E y un led externo conectado al pin J1.3 por medio de tokens enviados por el puerto serial; **leds-on** y **leds-off**.

![Ejemplo](https://github.com/unal-digital-electronic/litex-and-softcore-projects/blob/dev-cl-5a-75e-examples/cl-5a-75e-project-example/litex-vexriscv-blink/video/vexriscv-cl-5a-75e.gif)

![Explicación del ejempli del blink con riscv ](https://raw.githubusercontent.com/unal-digital-electronic/litex-and-softcore-projects/dev-cl-5a-75e-examples/cl-5a-75e-project-example/litex-vexriscv-blink/img/litex-vexriscv-colorlight5a-75e.png)

El gateware (emulación del hardware) consta de un softcore (vexriscv) el cual es construido con LiteX y sintetizado con herramientas libres como yosis y nextpnr, mientras que el firmware + bios de LiteX es cross-compilado con el compilador de riscv.

Tanto la imagen del gateware y de la bios son programados a la fpga, mientras que el firmware es cargado por el puerto serial(para éste ejemplo) haciendo uso de la bios de LiteX; ésto hace que en la creación de proyectos se pueda desarrollar el firmware (programa del softcore) y probarlo de manera independiente sin necesidad de volver a sintetizar el hardware (gateware).

A continuación se presentan los pasos para replicar éste ejemplo (Hola LiteX).

## Hardware

Para éste ejemplo se usó de la tarjeta Colorlight 5A-75E en la cual se extrajo el chip `74HC245` etiquetado como **u28** para facilitar la conexión de un adaptador USB-UART y poder dar ordenes al 

En la tarjeta Colorlight 5A-75E se requiere hacer la modificación mostrada en la siguiente imagen, donde se extrae el circuito integrado `74HC245` etiquetado como **U28**; Es necesario retirarlo y crear los puentes mostrados allí ya que éste integrado tiene un selector de control sobre la dirección del flujo de los datos.

![](https://raw.githubusercontent.com/unal-digital-electronic/litex-and-softcore-projects/dev-cl-5a-75e-examples/cl-5a-75e-project-example/litex-vexriscv-blink/img/cl-5a-75e-u28.jpg) 

* Herramientas de desarrollo -> [Instalación de herramientas de desarrollo con conda](https://github.com/unal-digital-electronic/litex-and-softcore-projects/wiki/Herramientas-para-FPGAs-Lattice)
* LiteX con soporte para la board colorlight5a-75e -> [Como instalar LiteX con soporte a la board colorlight 5a-75e](https://github.com/unal-digital-electronic/litex-and-softcore-projects/wiki/Instalaci%C3%B3n-de-Litex#litex-para-placa-colorlight-5a-75e)
* Programador para FPGA Lattice -> [link]() // TODO se requiere relacionar la lista de prgramadores
* Adaptador UART (USB-UART, Omega2, Raspberry...)
* Colorlight5a-75e //TODO se requiere relacionar modificaciones en el hardware

// TODO

https://github.com/unal-digital-electronic/litex-and-softcore-projects/tree/dev-cl-5a-75e-examples/cl-5a-75e-project-example/litex-vexriscv-blink



## Referencias

[trabucayre/litexOnColorlightLab004](https://github.com/trabucayre/litexOnColorlightLab004)

[litex-hub/fpga_101](https://github.com/litex-hub/fpga_101)
