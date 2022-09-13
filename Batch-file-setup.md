There are two basic ways to configure things so a batch file can call ArmorPacker.exe:

1. Configuring your PC.
2. Modify your `pack.bat` file.

Even though the first option sounds scary if you have never changed the `path` environment variable (which it's actually quite easy and foolproof) it has some benefits over the second method.

These are the benefits to both methods.

| Change path                                                            | Modify `pack.bat`                      |
| ---------------------------------------------------------------------- | -------------------------------------- |
| Do it once, then forget.                                               | No messing with Windows configuration. |
| If you change ArmorPacker.exe path, you only need to update one place. |                                        |

And some disadvantages.

| Change path                                                                    | Modify `pack.bat`                                                                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Sounds scarier.                                                                | If your path to ArmorPacker.exe changes, **you must update each `pack.bat` you've ever created**. |
| If you are really incompetent, you can actually mess up some Windows programs. |                                                                                                   |

## Configuring your PC

This setup only needs to be done once... at least, until you format your PC or something.

This configuration may sound intimidating if you have never done something like this, but it's quite easy (specially in modern Windows versions).

1. Add the folder where you have ArmorPacker.exe to the [path variable][path].
2. Restart your PC.

Once done, `ArmorPacker` will be recognized as a valid command and you can call it just like this:

```bat
ArmorPacker "x:\folder to pack" "file to publish"

```

If you ever change ArmorPacker.exe location you only need to update your `path` variable and restart your PC once again.

## Modifying `pack.bat`

This is a good alternative if you fear to modify Windows configuration, but it's a chore since **_you must make sure the path to ArmorPacker.exe is valid at all times_**.

If you ever change the program location for any reason, each of your `pack.bat` files will stop working and you need to update them again; one by one.

Lets suppose you have ArmorPacker.exe in the `x:\Armor Packer\` folder and you just copied `pack.bat` to the folder you want to pack.

When you open `pack.bat` in Notepad you will find this:

```bat
@echo off

set fileName=Name your mod here

ArmorPacker "%~dp0." "%fileName%"
```

You need to change the last line to this:

```bat
@echo off

set fileName=Name your mod here

"x:\Armor Packer\ArmorPacker.exe" "%~dp0." "%fileName%"
```

Notice how `"x:\Armor Packer\ArmorPacker.exe"` is surrounded by quotes `"`.

[path]: https://www.c-sharpcorner.com/article/how-to-addedit-path-environment-variable-in-windows-11/
