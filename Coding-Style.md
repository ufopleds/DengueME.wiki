# Coding Style
This is the coding standardization to develop in DengueME project. 

As we are using the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) as main reference, you can find detailed information on the link provided.

Also, this book is always a good choice to create a [Clean Code](https://www.amazon.com.br/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

# **Qt C++**
We are going to use a plug-in for Qt Creator to create a pattern for our code style. 

* Download Artistic Style for your platform [Astyle](http://astyle.sourceforge.net/)

### Unix:

1.  Navigate to your downloaded file and build it using the following code
```
cd astyle
cd build/mac
make 
```
2.  Switch to Qt environment and go to **Help > About Plugins > C++ > Beautifier** to enable the plugin.
3.  Restart Qt.
4.  Go to **Qt Creator -> Preferences -> Beautifier -> Artistic Style**
5.  Set up the Astyle path (inside bin folder) that we configured in step 1 as the image below. Change it in Artistic Style path. 

![Astyle tutorial](https://preview.ibb.co/iOZwEF/Screen_Shot_2017_09_12_at_8_23_43_PM.png)

6.  Check use file *.astylerc defined in project files 
7.  Click in Add, **Name** it "DengueME Code Style" and set this **Value**:
```
--style=google
--pad-oper 
--indent-switches
--indent-col1-comments
--pad-oper
--pad-comma
--align-pointer=type
--indent=spaces=2
--max-instatement-indent=120
```
8.  Go to **General** and Check Enable auto format on file save. After it, restart Qt again.
9.  To use it, just open your class and click in **Qt Creator -> Tools -> Beautifier -> Artistic Style -> Format Current File**

### Windows:

1. Follow the same steps from 2 to 9 as Unix System. You don't need to compile it on Windows, just get the exe path inside bin folder and configure it as step 2 through 9.

### Some Examples:

**Conditionals**

```
if (condition) {  // no spaces inside parentheses
  ...  // 2 space indent.
} else if (...) {  // The else goes on the same line as the closing brace.
  ...
} else {
  ...
}
```

**Loops**

```
for (int i = 0; i < kSomeNumber; ++i)
```

**Function Calls**

```
bool result = DoSomething(argument1, argument2, argument3);
```

**Boolean Expressions**

```
if (this_one_thing > this_other_thing &&
    a_third_thing == a_fourth_thing &&
    yet_another && last_one) {
  ...
}      
```