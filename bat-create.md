The easiest way is to copy the file named `pack.bat` (included with Armor Packer) to the folder you want to pack.

![](img/bat_zip.png)

![](img/bat_folder.png)

Make sure `pack.bat` is inside the same folder as [config.ini](Config.ini).

## Warning for advanced users

If you know how to create \*.bat files and want to create your own or want to run this app from the command line, there's a caveat you must know.

Having a command line parameter ending with the `\` character will make the program throw weird errors due to some technical issues you may not care about.

So, if the first argument for the program (the folder to be packed) expands to a folder name that ends with `\`, you will get a weird non-descriptive error.

For example, this will surely throw an error when calling `ArmorPacker.exe`:

```bat
ArmorPacker "C:\some dirs\dir to pack\" "my mod name"
```

The solution is to either remove the trailing `\` or use a `.` after it:

```bat
ArmorPacker "C:\some dirs\dir to pack" "my mod name"

:: This is also correct
ArmorPacker "C:\some dirs\dir to pack\." "my mod name"
```

Adding a `.` is specially useful when you have no control over how the dir name is generated and that's precisely the method used by the bundled `pack.bat` file:

```bat
:: This works
ArmorPacker "%~dp0." "%fileName%"

:: This throws an error
ArmorPacker "%~dp0" "%fileName%"
```
