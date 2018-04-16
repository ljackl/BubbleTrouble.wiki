## Coding Standard
[C++ Programming Style Guidelines](http://geosoft.no/development/cppstyle.html#General)  
[C++ Coding Standards Part 0: Automated Code Analysis](https://gist.github.com/lefticus/10191322)  
### Braces {}  
For this project we'll be using the following braces style  
```cpp
if (condition) {
      ...
}
```
This is based on the traditional Unix policy.

### Naming Conventions
Overall aim to be descriptive and consistent  

**General Naming Conventions**  
For general variables camelCase preferred.
```cpp
int savingsBalance;
bool isAlive;
```
Types start with capitals: `MyClass`  
Functions and variables start with lower case: `myMethod`  
Constants are all capital: `const int PI=3.14159265358979323;`  

### Comments
Single line comment blocks should use `//`, not `/* *`.
```cpp
// this function does something
int myFunc()
{
    ...
}
```
To comment out blocks of code use `/* *`.
```cpp
/*
// this function does something
int myFunc()
{
    ...
}
*/
```

### Formatting
* spaces preferred over tabs for indentation (use tab but save as spaces)
* 4 space characters per indent

## Tutorials
**Project Setup**  
[Creating an SFML project on Mac OS using CLion and CMake](http://www.gamefromscratch.com/post/2015/06/02/Creating-an-SFML-project-on-Mac-OS-using-CLion-and-CMake.aspx)  

**Environement Setup**  
[SFML and Linux](https://www.sfml-dev.org/tutorials/2.4/start-linux.php)  
[SFML and Visual studio](https://www.sfml-dev.org/tutorials/2.4/start-vc.php)  


**Games Programming**  
[SFML C++ Tutorial Series](http://www.gamefromscratch.com/page/SFML-CPP-Tutorial-Series.aspx)  
[Building your first SFML game project](http://gamecodeschool.com/sfml/building-your-first-sfml-game-project/)  
[Coding a simple Pong game with SFML](http://gamecodeschool.com/sfml/coding-a-simple-pong-game-with-sfml/)  