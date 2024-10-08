# BamOS Documentation / Wiki

This Wiki will help you better understand the functioning of the OS,
the structure of the project, and its conceptual foundation.

## Preface

The main goal is to develop a fast and multifunctional OS that will be compatible
with user applications built for other systems (primarily GNU/Linux and Windows).
Despite this, it should remain as simple and concise as possible.

Other important aspects include the cleanliness and simplicity of the code itself, having good documentation, and maximum accessibility. These should become distinctive features of BamOS.

## Content

All general parts are listed here:

  - [**Philosophy**](./Philosophy.md)
  ---

  - [**Kernel docs**](./Kernel.md)
  ---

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