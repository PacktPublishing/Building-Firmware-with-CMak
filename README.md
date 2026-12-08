<h1 align="center">Building Firmware with CMake, First Edition</h1>

<p align="center">
  This is the code repository for
  <a href="https://www.packtpub.com/en-us/product/building-firmware-with-cmake-first-edition-9781807307431">
    <strong>Building Firmware with CMake, First Edition</strong>
  </a>, published by Packt.
</p>

<h2 align="center">A Practical Guide to Automating Embedded Builds, Tests, and Release Artifacts</h2>

<p align="center">Amar Mahmutbegović</p>

<p align="center">
  <a href="https://a.co/d/01J0qcPx" title="Get your copy on Amazon">
    <img width="32" alt="Amazon" src="https://cdn-icons-png.flaticon.com/512/15466/15466027.png">
  </a>
</p>

---

## About the Book

<p align="center">
  <a href="https://www.packtpub.com/en-us/product/building-firmware-with-cmake-first-edition-9781807307431">
    <img src="https://content.packt.com/B37451/cover_image_small.jpg" alt="Building Firmware with CMake, First Edition" height="256">
  </a>
</p>

Modern firmware builds rarely stop at "compile and flash." You are juggling multiple boards, cross toolchains, code generation, third-party libraries, and tests, often held together with ad-hoc scripts and vendor IDE projects. In *Building Firmware with CMake*, you will learn how to make your firmware builds repeatable, ensuring the same inputs produce the same binaries on different machines.

This book takes a practical, firmware-first approach. You will set up pinned toolchains, lock external dependencies, and structure projects for multi-target builds. You will automate the steps that make embedded projects complex, including code generation and configuration variants. You will also add unit tests on the host and integration tests using simulators, so regressions are caught early and build results are trustworthy.

Written by an embedded C++ engineer and author who builds and ships firmware for real products, this book focuses on patterns you can apply immediately to your own MCU projects. By the end, you will be able to build and test firmware in a consistent, maintainable way across targets and environments.

This repository contains the code examples accompanying the book. STM32 microcontrollers serve as the running example, and all firmware examples can be built and executed using the Renode simulator, so no physical hardware is required.

**Get your copy:**

- [Packt](https://www.packtpub.com/en-us/product/building-firmware-with-cmake-first-edition-9781807307431)
- [Amazon](https://a.co/d/01J0qcPx)

*Free ebook access requires email sign-up and proof of purchase.*

---

## Key Learnings

By working through the examples in this repository, you will learn how to:

- Set up a reproducible firmware build environment.
- Write and understand core CMake build logic.
- Replace ad-hoc and IDE-generated builds with modern, target-based CMake.
- Cross-compile bare-metal firmware for STM32 microcontrollers.
- Run firmware in the Renode simulator without physical hardware.
- Package reusable components and manage third-party dependencies.
- Integrate code generation into the build system.
- Establish host-based and on-target testing workflows using CTest.
- Use CMake Presets for different build configurations.
- Pin toolchains and dependencies for reproducible builds.
- Scale firmware projects across multiple MCU targets.
- Organize project structure and automate release workflows.

---

## Repository Structure

The repository is organized by book chapter. Each chapter contains the corresponding code examples and supporting files.

| Directory | Description |
|---|---|
| [Chapter01](Chapter01) | A First Build with CMake in Docker |
| [Chapter02](Chapter02) | Building and Running Hello World on the STM32 Target in the Renode Simulator |
| [Chapter03](Chapter03) | Creating Your First CMake Library |
| [Chapter04](Chapter04) | Working with Third-Party CMake-Enabled Projects (nanopb) |
| [Chapter05](Chapter05) | Host-to-Firmware Data Contract with Protocol Buffers |
| [Chapter06](Chapter06) | Running End-to-End Firmware Tests in Renode with CppUTest, CTest, and Coverage |
| [Chapter07](Chapter07) | CMake Presets for Host and Target Builds |
| [Chapter08](Chapter08) | Pinned Toolchains and Reproducible Builds |
| [Chapter09](Chapter09) | Building Firmware for Multiple Microcontrollers |
| [Chapter10](Chapter10) | Wrapping Up: Project Structure and Workflows |

### Shared Components

Several directories contain reusable libraries and components shared across the chapter examples.

| Directory | Description |
|---|---|
| [STM32F0xx_HAL](STM32F0xx_HAL) | STM32F0 Hardware Abstraction Layer (HAL) configured as an in-tree CMake library. |
| [STM32F0xx_HAL_Fetched](STM32F0xx_HAL_Fetched) | STM32F0 HAL consumed using CMake FetchContent. |
| [STM32F0xx_HAL_Fetched_Toolchain](STM32F0xx_HAL_Fetched_Toolchain) | STM32F0 HAL with architecture-specific compiler flags configured in the toolchain file. |
| [STM32F4xx_HAL_Fetched_Toolchain](STM32F4xx_HAL_Fetched_Toolchain) | STM32F4 HAL used in the multi-MCU build examples. |
| [nanopb](nanopb) | nanopb fetched at a pinned commit, with Protocol Buffers code generation support. |
| [CppUTest](CppUTest) | CppUTest configured for both host-based and bare-metal testing. |

---

## Development Environment

The repository includes a `Dockerfile` and a VS Code Dev Container configuration to provide a consistent and reproducible development environment.

The development image is based on **Ubuntu 24.04** and includes the following tools:

| Tool | Version / Description |
|---|---|
| Ubuntu | 24.04 |
| CMake | 3.31.11 |
| Arm GNU Toolchain | 14.3.rel1 (`arm-none-eabi`) |
| Renode | 1.16.1 |
| Ninja | Build system |
| GCC | GNU Compiler Collection |
| gcovr | Code coverage reporting |
| protobuf-compiler | Protocol Buffers code generation |
| Python | Python 3 |

Both **x86_64** and **aarch64** host architectures are supported.

### Requirements

To work with the repository, you will need:

- [Git](https://git-scm.com/) to clone the repository.
- [Docker](https://docs.docker.com/get-docker/) to build and run the development container.
- [Visual Studio Code](https://code.visualstudio.com/) (recommended).
- [VS Code Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

The required compiler, build tools, simulator, and supporting utilities are provided by the development container.

### Using the VS Code Dev Container

The recommended way to work with the examples is through the provided Dev Container.

1. Install Docker and make sure the Docker engine is running.
2. Install Visual Studio Code.
3. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).
4. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/Building-Firmware-with-CMake.git
   ```

5. Open the cloned repository in VS Code.
6. Open the Command Palette (`Ctrl+Shift+P`).
7. Select **Dev Containers: Reopen in Container**.
8. Wait for the development container to build and start.

Once the container is running, the repository is mounted at:

```text
/workspace
```

You can then build and run the chapter examples using the tools and dependencies already installed in the container.

### Using Docker Directly

If you prefer not to use VS Code, you can also use the provided `Dockerfile` to build and run the development environment directly with Docker.

The same development tools and dependencies are available inside the container.

---

## Chapters

The book is organized into ten chapters, progressing from basic CMake builds to reproducible, multi-target firmware workflows.

1. **Chapter 1:** A First Build with CMake in Docker
2. **Chapter 2:** Building and Running Hello World on the STM32 Target in the Renode Simulator
3. **Chapter 3:** Creating Your First CMake Library
4. **Chapter 4:** Working with Third-Party CMake-Enabled Projects (nanopb)
5. **Chapter 5:** Host-to-Firmware Data Contract with Protocol Buffers
6. **Chapter 6:** Running End-to-End Firmware Tests in Renode with CppUTest, CTest, and Coverage
7. **Chapter 7:** CMake Presets for Host and Target Builds
8. **Chapter 8:** Pinned Toolchains and Reproducible Builds
9. **Chapter 9:** Building Firmware for Multiple Microcontrollers
10. **Chapter 10:** Wrapping Up: Project Structure and Workflows

---

## About the Author

**Amar Mahmutbegović** is the co-founder and head of engineering at Semblie, where he leads the utilization of modern C++ for firmware development.

His expertise extends to working on BLE consumer devices and medical devices, delivering sophisticated solutions for a wide range of clients, including start-ups. Amar's dedication to innovation helps bring electronic product ideas to the world.

Amar actively shares the benefits of C++ in the embedded community through blogs and LinkedIn. He also mentors young engineers, enhancing their skills in modern development practices.

His work aims to make embedded systems more accessible, maintainable, and scalable, bridging the gap between traditional methods and modern efficiencies for developers worldwide.

---

## Other Related Books

- [Minimal CMake, First Edition](https://www.packtpub.com/en-us/product/minimal-cmake-first-edition-9781835087312)
- [Modern CMake for C++, Second Edition](https://www.packtpub.com/en-us/product/modern-cmake-for-c-second-edition-9781805121800)

---

## License and Usage

The code examples in this repository are provided to accompany *Building Firmware with CMake, First Edition*, published by Packt.

Please refer to the repository's license and individual third-party component licenses for applicable usage and redistribution terms.

---
