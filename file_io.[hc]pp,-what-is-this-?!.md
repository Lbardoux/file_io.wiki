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
#include "file_io.hpp"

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

### getFullNameOfFile()
This one is particular, it's base on a common issue, about getting the right name for a file on your project tree.
For example, from the root, your file name is : `assets/xml/myFile.xml`
But, if you launch your program for another directory, it won't work (obviously).
Using argv[0], this function will give you the absolute path of this file, and you just have to care about the path from the root of your project.
```c++
#include <string>
#include <iostream>
#include "file_io.hpp"

int main(int argc, char **argv)
{
   std::string fullname;
   getFullNameOfFile("assets/xml/myFile.xml", argv[0], fullname);
   std::cout << "Absolute path : " << fullname << std::endl;
   return 0;
}
```
### readFromLine()
When you're talking about parsing, classic formats already got a full bunch of efficient libraries (about xml, json, ...).
But for a simple format file, there is not such things.

And I'm not talking about your own style for file formatting.

Anyway, some formats work like that :

`int int int` or `float float float float`
And that's where this function will help you !
```c++
#include <string>
#include <fstream>
#include <vector>
#include "file_io.hpp"

int main(void)
{
   std::ifstream file;
   openFileAsReadOnly(std::string("test.txt"), file);
   std::vector<int> vec;
   try
   {
      vec = readFromLine<int, std::vector>(file);
      // work with this line, an empty container means there was a line with the wrong format.
   }
   catch(std::string &exception)
   {
       std::cout << "EOF" << std::endl;
   }
   file.close();
   return 0;
}
```