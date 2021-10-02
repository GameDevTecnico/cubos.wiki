##### Terminal

1. Install *[CMake](https://cmake.org/install/)* on your terminal.
2. Open your terminal and navigate to the *cubos* directory.
3. Run the following commands:

```cmake -H. -Bbuild```

```cmake --build build```

Also, you can use versions of the required libraries that are installed on your computer already, outside the repository. This makes the compiling process faster. Just don't use the ```--recursive``` flag when cloning the repository, and install the dependencies yourself. Then instead of the commands above, run the following: 

```cmake -H. -Bbuild -DGLFW_USE_SUBMODULE=OFF -DGLM_USE_SUBMODULE=OFF -DYAMLCPP_USE_SUBMODULE=OFF```