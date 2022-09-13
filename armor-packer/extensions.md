# extensions

**_OPTIONAL_**

Any file with any of these extensions will be added to your packed file, otherwise they are ignored.

There are two exceptions to this rule:

1. `modinfo.ini` will be included no matter what, since it is needed by Fluffy.
2. The screenshot for your armor option will be taken directly from `modinfo.ini`.

## Format

Extensions are separated by comma.

      extensions=ext1,ext2,ext3...

**Notice how none of them has a period in their name**.\
You can include periods if you want, but they aren't actually required.

This works:

      extensions=.mesh,.tex

This does exactly the same, but it's less of an insult to the eyes:

      extensions=mesh,tex

## More on extensions

Because this program is designed to be used to pack armors, their related files and nothing else, **it will always search for files that have your desired extension plus a bunch of weird numbers**.

For example, this value:

      extensions=mesh

Will pack both of these files:

      my rise armor.mesh.2008058288
      my sunbreak armor.mesh.2109148288

But not this file:

      lololol.mesh

## Default value

If you ommit the `extensions` variable, it will default to `mdf2,mesh,chain`: the most common type of armor files to be distributed.
