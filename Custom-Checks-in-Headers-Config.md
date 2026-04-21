There's 2 ways to check values under a header, and there's 2 special methods you may want to use. 

*Checking values under a header:* 

1. string

A string check lets you specify exactly what a value should be for every cell in a column (under a header). For example, if I know that the license for a particular collection will always be "http://creativecommons.org/licenses/by-nc-nd/4.0/", then I can write a check to make sure it's that. 

Under the license header, I would write this:
```yaml
license:
  - string: http://creativecommons.org/licenses/by-nc-nd/4.0/
    which: all
```
The license is referring to the header I'm checking values for, the string shows what it should be, and the which specifies which values to apply it to (you can assume this will always be all<sup>1</sup>).

2. regex

A regex check lets you check that values for a field that can change have an acceptable format. For example, the identifier might always start with "PH395_UP" followed by some characters. We can do a regex check to make sure the values fit that, even without knowing the specific values in a given identifier. It follows the same format, looking like:
```yaml
identifier:
  - regex: ^PH395_UP\S*$
    which: all
```
In this case, '\S*' is a regex part indicating there can be any number of non-whitespace characters at the end.

To check what your regex is doing, you could test it on [regex101](https://regex101.com/). For a tutorial, you could check [regexone](https://www.regexone.com/).

*Special methods:*

1. check_filenames_assets

This checks that filenames in your spreadsheet actually match the file names in your assets folder.

It looks like this:

```yaml
file:
  - method: check_filenames_assets
    args: ['file']
```

The args value is the spreadsheet header under which you list the file names that should exist in assets.

3. identifier_file_match

This checks that the identifier for each work matches the file name. It's matching the identifier column values to the file column values, and you specify whatever file extension you have in the args.

It looks like:

```yaml
file:
  - method: identifier_file_match
    args: ['.tif']
```

You should replace .tif with whatever your files actually end with. 

Note you can have both special methods under a single 'file:' key.


You can write as many checks as you need. In theory, you could fully customize every header with its own check to have 100% coverage of your data and ensure it never has errors. 


***

<sup>1</sup> 'Which' indicates whether the check should be applied to all rows (all), complex-object parent rows, or complex-object child rows (item). This doesn't work as of 3/12/2026, so don't use anything except all.