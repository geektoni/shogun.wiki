# Shogun Formatting Guidelines

Since Shogun is a big project with many contributors, we have decided to define some general coding guidelines to create a "Shogun Standard" which should be followed while writing code for the toolbox. Please make sure that your patches conform to these guidelines, otherwise our Continuous Integration tools will spot these errors and they will mark your pull requests as failed.

You can use our custom script, located in `<your_shogun_source_dir>/scripts/check_format.sh` to see if the code you have written follows our guidelines. The script will also give you instruction on how to fix style errors. 

## Formatting Guidelines

### Function Parameters
Align horizontally function parameters, but if they don't fit on a single line then break.
```C++
// Small function call
function("a", "few", "parameters"); 

// Long function call with many params
function(
    "too", "many", "parameters", "for", "this", "function");
```
### Short Code Blocks
Avoid to contract simple statement to a single line (and also functions). This means that code like this:
```C++
if (a) return;

for (int i = 0; i < 10; i++) cout << i << endl;

while (true) cout << "true" << endl;
```
is forbidden and must be written this way:
```C++

if (a) 
    return;

for (int i = 0; i < 10; i++) 
    cout << i << endl;

while (true) 
    cout << "true" << endl;
```
### Brace wrapping
Braces must be placed on a separated new lines (this applies to `while`, `for`, `class` etc.), for instance:
```c++
if (a)
{
   //code
}
else 
{
   //other code
}
```


## Shogun Style Checker

Shogun use an automatic style checker (namely [Clang Format](http://releases.llvm.org/3.8.0/tools/clang/docs/ClangFormat.html)) to verify if the pull requests code complains
with Shogun coding guidelines.




