To build the framework, simply type `make` in the main folder.

By default, the framework will be compiled with CUDA support. If you do not to compile with CUDA support or the system does not have a GPU, change the first line in the Makefile to
```
GPU=0
```