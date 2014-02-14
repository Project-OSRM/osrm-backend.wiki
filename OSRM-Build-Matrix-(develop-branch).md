Below is a table that lists working platforms for OSRM using cmake as build tool:

| OS           | Compiler    | Boost   | Result        | Note  |
|:-------------|------------:|:-------:|:-------------:|------:|
| Debian Wheezy| LLVM/clang 3.4 | 1.49 |  ![OK](https://github.com/images/icons/emoji/green_heart.png) | Jenkins |
| Debian Wheezy| GCC 4.7.2 | 1.49 |  ![OK](https://github.com/images/icons/emoji/green_heart.png) | Jenkins |
| Ubuntu 11.10 | GCC 4.6.1   | 1.46    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| Demo server |
| Ubuntu 12.10 | ICC 13.0.1  | 1.49    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| Ubuntu 12.10 | GCC 4.7.2   | 1.49    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| Ubuntu 12.10 | LLVM/clang 3.0    | 1.49    | ![Broken](https://github.com/images/icons/emoji/broken_heart.png) | Luabind issue, osrm-routed builds ok |
| Ubuntu 13.04 | GCC 4.7.3   | 1.49    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| Ubuntu 13.10 | GCC 4.8.1   | 1.53    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| Ubuntu 13.10 | LLVM/clang 3.3   | 1.53    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| Ubuntu 13.10 | LLVM/clang 3.4 (nightly)   | 1.53    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| CentOS 6.4 | GCC 4.7.2   | 1.54    |  ![Broken](https://github.com/images/icons/emoji/broken_heart.png)| Issue with STXXL 1.3--> GLIB. This can break CentOS.
| OS X 10.8    | LLVM/clang .1    | 1.53    | ![OK](https://github.com/images/icons/emoji/green_heart.png)|  is requiter. This can break CentOS. |
| OS X 10.8.4  | LLVM/clang 3.3    | 1.53    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| |
| OS X 10.9    | LLVM/clang 3.3    | 1.55    | ![OK](https://github.com/images/icons/emoji/green_heart.png)| using C++11, libc++ |

Please note that this does not mean that the code runs without any issues on these platforms.