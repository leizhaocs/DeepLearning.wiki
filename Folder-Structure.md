The source code of DeepLearning framework contains the following folders and files:

> **LICENSE**
--- This file is the license file.

> **Makefile**
--- This is the makefile for make. Change the options to control how the framework will be compiled.

> **README.md**
--- This file contains the basic information of how to compile and run the framework.

> **cfg/**
--- This folder contains all the tested config files. Some of the most common structures (e.g. AlexNet, VGG, etc.) are included in this folder. It is recommended to modify from an existing config file to create your own network structure.

> **data/**
--- This folder contains three sample training datasets (i.e., MNIST, Cifar10 and SVHN). You can create your own folder for new datasets.

> > **mnist/**
--- The MNIST dataset.

> > > **download_mnist.py**
--- Run this python code to automatically download MNIST dataset.

> > **cifar10/**
--- The Cifar10 dataset.

> > > **download_cifar10.py**
--- Run this python code to automatically download cifar10 dataset.

> > **svhn/**
--- The SVHN dataset.

> > > **download_svhn.py**
--- Run this python code to automatically download SVHN dataset.

> **obj/**
-- This folder contains all object files generated during the compilation.

> **python/**

> **weights**
--- The saved weights after training are stored in this folder by default.

> **src/**
--- This folder contains all the source code of the framework.