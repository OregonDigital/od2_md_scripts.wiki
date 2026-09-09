There's 5 ways to check values under a header.

*Checking values under a header:* 

**1. string**

A string check lets you specify exactly what a value should be for every cell in a column (under a header). For example, if I know that the license for a particular collection will always be "http://creativecommons.org/licenses/by-nc-nd/4.0/", then I can write a check to make sure it's that. 

Under the license header, I would write this:
```yaml
license:
  - string: http://creativecommons.org/licenses/by-nc-nd/4.0/
    which: all
```
The license is referring to the header I'm checking values for, the string shows what it should be, and the which specifies which values to apply it to.

**2. regex**

A regex check lets you check that values for a field that can change have an acceptable format. For example, the identifier might always start with "PH395_UP" followed by some characters. We can do a regex check to make sure the values fit that, even without knowing the specific values in a given identifier. It follows the same format, looking like:
```yaml
identifier:
  - regex: ^PH395_UP\S*$
    which: all
```
In this case, '\S*' is a regex part indicating there can be any number of non-whitespace characters at the end.

To check what your regex is doing, you could test it on [regex101](https://regex101.com/). For a tutorial, you could check [regexone](https://www.regexone.com/).

**3. check_filenames_assets**

This checks that filenames in your spreadsheet actually match the file names in your assets folder.

It looks like this:

```yaml
file:
  - check_filenames_assets: ['file']
```

The value where 'file' is is the spreadsheet header under which you list the file names that should exist in assets.

**4. identifier_file_match**

This checks that the identifier for each work matches the file name. It's matching the identifier column values to the file column values, and you specify whatever file extension you have in the args.

It looks like:

```yaml
file:
  - identifier_file_match: ['.tif']
```

You should replace .tif with whatever your files actually end with. 

**5. validate_controlled_vocab**

This checks values in a field against valid vocabulary formats (according to the MAP) for a given controlled vocabulary. 

It looks like:
```yaml
creator:
  - validate_controlled_vocab: ['creator']
    which: all
```

So far there is only validation for creator and subject controlled vocabularies, but more are on the way. You don't have to specify any extra information here besides the column and, optionally, complex or regular works because we check automatically against all MAP vocabularies associated with a controlled vocabulary.

You can write as many checks as you need. In theory, you could fully customize every header with its own check to have 100% coverage of your data and ensure it never has errors. 

Note as you write checks that most checks split csv values on pipe separators and enumerated headers (e.g. subject_1, subject_2...). This means that for these checks, in particular regex checks, you should not try to include multiple values in your expected value.

***

Check / Field | Summary | Possible Values | Details
--- | --- | --- | ---
string | Match a specified value exactly | Any string, ex `PH395 UP` | Splits on pipe separators and enumeration
regex | Match a specified regex pattern | Any regex, ex `^202[0-9]{1}-\d{2}-\d{2}$` | Splits on pipe separators and enumeration
check_filenames_assets | Compare file names in the csv against the files in the assets folder | `['file']`, or whichever column lists file names | Assumes file names are unique per csv. Splits on pipe separators and enumeration
identifier_file_match | Match the identifier to the filename. Select a file ending to remove from the filename in the match. | `['.tif']`, or any other file ending | Does not split on pipe separators or enumeration
validate_controlled_vocab | Check that values are valid for a given controlled vocab | `subject`, `creator`, `workType` | Splits on pipe separators and enumeration
which | Used under checks to determine what rows to apply the check to | `all`, `complex`, `item` | Splits on pipe separators and enumeration