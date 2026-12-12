# F401-RE i2c Scanner

Tool that does a scan over all possible i2c addresses to help with debugging

## Demo

![Demo](docs/output.png)

## Overview

I had some issues finding good documentation for a sensor so I decided to make a tool I could use to identify the i2c address

## Features

- UART connection for printing info over USB
- Identifies all connected i2c devices


### Prerequisites

- Cmake, GCC
- STM32 Nucleo F401-RE

### Build and Flash

```bash
git clone https://github.com/mason-fernandez/i2c_scanner
cd i2c_scanner
make
make flash
```

## License

MIT

## Contact

Mason Fernandez · [LinkedIn](https://linkedin.com/in/mason-fernandez) · [GitHub](https://github.com/mason-fernandez)
