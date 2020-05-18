# Litex

## Litex para placa Colorlight 5A-75E

Por ahora como **no** se tiene el esquemático de ésta placa, se está portando los [pines de la placa Colorlight 5A-75B](https://github.com/q3k/chubby75/blob/master/5a-75b/hardware_V7.0.md) a las fuentes de LiteX a través de un [fork que hemos realizado a litex_boards](https://github.com/unal-digital-electronic/litex-boards), las fuentes agregadas son:

* [litex_boards/platforms/colorlight_5a_75e.py](https://github.com/unal-digital-electronic/litex-boards/blob/master/litex_boards/platforms/colorlight_5a_75e.py)
* [litex_boards/targets/colorlight_5a_75e.py](https://github.com/unal-digital-electronic/litex-boards/blob/master/litex_boards/targets/colorlight_5a_75e.py)

Se reitera que éste soporte esde prueba y por tanto está en desarrollo, para instalarlo siga las instrucciones
de abajo.

### Instalación de Litex con soporte para Colorlight 5A-75E

[![asciicast](https://asciinema.org/a/331503.svg)](https://asciinema.org/a/331503)

## Referencias

[enjoy-digital/litex](https://github.com/enjoy-digital/litex)