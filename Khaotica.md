# What the hell is that!?

Say Hi to the **Khaotica:** Universal generic bitestream analyzer inspired by FLAVOR. More information about FLAVOR is available at its [home page](http://flavor.sourceforge.net/)


# What can it do?

Khaotica uses Flavor description to parse bitstream. Parsed information could be dumped to text, edited and be written back to bitstream. Don't need to make from scratch bitstream reader taking care about byteendian, bit order, codes Exp-Golomb etc. Just copy or write flavor description and Khaotica will do the rest for you.


# How it works?
Khaotica uses Bison\Flex grammar from origin Flavor package to do lexical and syntax parsing of Flavor script. Abstract Syntax Tree is passed to LLVM C++ API to generated LLVM bytecode modules to integrate Flavor entities and preimplemented basis block like IO abstraction, bit read\write operation, endian handling etc. After that Bytecode module could be executed in runtime with set of callback and extension.


# Future development
There are a lot of place to improve:
* SDK to extend functionality
* Graphical User Interface
* Dynamic bitstream viewer: parsing on the fly, editing\writing on the fly
