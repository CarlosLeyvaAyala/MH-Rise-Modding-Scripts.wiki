Running a batch file for packing your mod is the easiest and fastest method to use. It's highly recommended.

This batch ifle should call ArmorPacker.exe with the command line arguments it needs to work.

Even though it's the easiest method, some setup is required before you can use it.

The basic gist is:

1. Create a \*.bat file inside the folder you want to pack.
2. Do some configuration so the file can be run.

Once that's done, each time you double click that \*.bat file, it will call Armor Packer with your mod name.

Next sections will explain this procedure.

## Setup

### Configuring your PC

This configuration may sound intimidating if you have never done something like this, but it's quite easy (specially in modern Windows versions).

1. Add the app folder to the [path variable][path].
2. Restart your PC.

Once done, you can copy

```bat
@echo off

set fileName=Name your mod here

ArmorPacker "%~dp0." "%fileName%"
```

[path]: https://www.c-sharpcorner.com/article/how-to-addedit-path-environment-variable-in-windows-11/
