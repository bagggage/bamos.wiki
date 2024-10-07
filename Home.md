# BamOS Documentation / Wiki

### This is Wiki pages provide an overview of the project, it's structure and other detailed information.

## Sections

- All general documentation parts are listed here:
  - ### [Kernel docs](./kernel)

## Project structure

Most important entries:
```sh
.
├── config # contains configuration files for image generation and kernel linking
├── src
│   ├── debug-maker # debug symbols maker sources
│   └── kernel # kernel sources
├── third-party # other used utilities
│   ├── boot # contains bootloader executables
│   └── uefi # uefi firmware for QEMU
├── build.zig
└── ... # other
```

Sources structure:
```sh
.
├── debug-maker
└── kernel
    ├── arch # architecture dependent code
    │   ├── template # useful template, contains all necessary code that must be implemented per each arch.
    │   └── x86-64 # x86-64 architecture implementation
    ├── dev # hw dependent stuff
    │   ├── drivers # internal kernel drivers
    │   └── stds # hardware standards implementations 
    ├── utils # all utility code, structures etc. placed here
    ├── vfs # file system code
    ├── video # video related code
    └── vm # virtual memory subsystem
```