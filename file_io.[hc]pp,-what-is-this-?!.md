Welcome to the file_io wiki!

## Purpose
These files offer a simple way (for me) to parse some files like OFF.
The library is only compose of 3 functions, so at least it is not complicated to find your way through

## Functions example
###  openFileAsReadOnly()
As it name suggests, it will open a file as read only.
```c++
#include <string>
#include <fstream>

 int main(void)
 {
    std::string fname("test.txt");
    std::ifstream file;
    openFileAsReadOnly(fname, file);
    // Do whatever you want with this file ...
    file.close();
    return 0;
 }
```
