# modInternalPath

**_REQUIRED_**

This is the path where your files will be actually installed by Fluffy.

## Example

By assigning this variable the value `natives\STM\player\mod\f\pl210` you are telling all the files inside your mod will be installed inside that folder.

![](img/config_ini_path_example.png)

Notice how there are no subfolders inside `x:\some folders\210 Narwa\00 Base`, only files that will be actually distributed, yet thanks to this variable the generated \*.7z file correctly adds those files to `option_name\natives\STM\player\mod\f\pl210`.

![](img/config_ini_pathzip_example.png)
