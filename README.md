# Ethiopian ↔ Gregorian Calendar Converter

A lightweight, bidirectional calendar conversion tool built with C++ for converting dates between the Ethiopian and Gregorian calendar systems.

## Overview

The Ethiopian calendar differs from the Gregorian calendar in its year structure, month lengths, and leap-year calculations.

This project provides an interactive command-line tool for converting dates between these two calendar systems.

## Features

- Ethiopian to Gregorian date conversion
- Gregorian to Ethiopian date conversion
- Interactive command-line interface
- Basic date input validation
- Lightweight C++ implementation

## Technologies

- C++
- Standard C++ Library

## Getting Started

### Prerequisites

- GCC or a compatible C++ compiler

### Clone the Repository

```bash
git clone https://github.com/sofonias-dawit/Ethiopian-to-Gregorian-Calendar-converter.git
cd Ethiopian-to-Gregorian-Calendar-converter
```

### Compile

```bash
g++ "Calendar Converter.cpp" -o calendar_converter
```

### Run

**Linux / macOS**

```bash
./calendar_converter
```

**Windows**

```bash
.\calendar_converter.exe
```

## Usage

After launching the program, select the desired conversion option:

- Ethiopian to Gregorian
- Gregorian to Ethiopian

Follow the on-screen instructions to enter the date.

## Project Structure

```text
Ethiopian-to-Gregorian-Calendar-converter/
├── Calendar Converter.cpp
└── README.md
```

## Current Limitations

The project is currently in its early development stage. Calendar calculations and date validation may require further improvements, particularly around leap years and calendar boundaries.

## Roadmap

- [ ] Improve leap-year calculations
- [ ] Improve date validation
- [ ] Add automated unit tests
- [ ] Refactor conversion logic into a reusable library
- [ ] Support additional input formats
- [ ] Develop a web-based interface
- [ ] Explore language bindings and package distribution

## Potential Use Cases

- Ethiopian calendar date conversion
- Educational projects
- Calendar-based applications
- Ethiopian business software
- Developer reference implementations

## Contributing

Contributions, suggestions, and bug reports are welcome.

Feel free to open an issue or submit a pull request.

## Author

**Sofonias Dawit**

Full Stack Web Developer

- GitHub: [sofonias-dawit](https://github.com/sofonias-dawit)
- Portfolio: [sofonias.vercel.app](https://sofonias.vercel.app)

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
