# Vijayakrishna V HW01 - Cross-Compiled C Application and Shared Library

## Objective

Create a C application and a shared library for AArch64 Linux
using an x86_64 Linux development host.

## Target Architecture

AArch64 Linux (64-bit ARM)

## Toolchain

aarch64-linux-gnu-

## Project Files

- main.c - Application entry point.
- message.c - Shared library implementation.
- message.h - Function declaration.
- Makefile - Build automation.
- hello - Cross-compiled executable.
- libmessage.so - Cross-compiled shared library.

## Build

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
