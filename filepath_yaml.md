# `filepaths.yaml` config file
🚧 *this wiki is under construction* 🚧

A `filepaths.yaml` file must exist in the following location in order to run `process.py`
```
od2_md_scripts/
    filepaths.yaml # <<< must be at top level of repository folder 
    od2validation.py
    process.py
    ...more .py files...
    config/
    notes/
    ...more directories...
    ...
```

**Create/edit YAML using the following structure**  
```YAML
metadata:
- absolute_filepath.xlsx|csv
- sheet_or_tab_name_for_xlsx # omit for CSV
assets: absolute/filepath/to_assets
```

**Reference: data structure as JSON**  
```JSON
{
    "metadata": [
        "absolute_filepath.xlsx|csv",
        "sheet_or_tab_name_for_xlsx"
    ],
    "assets": "absolute/filepath/to_assets"
}
```
