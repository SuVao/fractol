# Fract-ol

A graphical fractal explorer written in **C**, using MiniLibX on Linux.

## Fractals

The program entry point accepts three modes:

- **Mandelbrot:** `./fractol mandelbrot`
- **Julia:** `./fractol julia <real> <imaginary>`
- **Phoenix:** `./fractol phoenix <parameter-1> <parameter-2> <parameter-3>`

The Julia and Phoenix modes accept numeric parameters from the command line. The implementation uses complex-number calculations, iterative rendering, and colour interpolation.

## Build

### Requirements

- Linux with an X11 development environment.
- A C compiler and GNU Make.
- X11 development libraries required by MiniLibX.

Build the application:

```bash
make
```

The Makefile builds the bundled `minilibx-linux` dependency and links the executable as `fractol`.

## Run

```bash
./fractol mandelbrot
./fractol julia -0.7 0.27015
./fractol phoenix 0.566 0.0 0.0
```

The parameter examples are illustrative numeric inputs; available interactions and rendering behaviour are defined by the current source.

## Project structure

- `src/`: program entry point, initialization, rendering, event handling, colour logic, and mathematical utilities.
- `inc/fractol.h`: shared data structures, constants, and function declarations.
- `minilibx-linux/`: bundled MiniLibX implementation and documentation.

## Make targets

```bash
make       # build
make clean # remove project and MiniLibX object files
make fclean # remove object files and the executable
make re    # clean and rebuild
```

## Concepts

Complex arithmetic, iterative numerical methods, coordinate mapping, pixel buffers, event loops, mouse and keyboard input, and colour interpolation.
