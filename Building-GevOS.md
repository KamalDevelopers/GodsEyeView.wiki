### To build GevOS you need a cross-compiler

You can use a script that does all the heavy lifting for you.
The script and instructions how to use it is in the link below:

https://github.com/Edersteiner/CrossCompilerScript

When your finished and you have a working cross compiler, you can follow the rest of this article.

***

To build and run GevOS you need to install:
* qemu
* ninja-build
* mtools
* xorriso (libisoburn)
* clang-format (optional for personal use, required if you want to contribute)

These should be available in your Distros package repository. 

***

1. Clone GevOS
```
git Clone https://github.com/KamalDevelopers/GevOS.git
```

2. Navigate into the GevOS directory
```
cd GevOS
```

3. build and run
```
ninja && ninja run
```

***
GevOS should now compile correctly and automatically launch in Qemu.
