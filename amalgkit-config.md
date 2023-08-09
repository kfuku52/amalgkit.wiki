## Setting up metadata config files with `amalgkit config`

`amalgkit config` will help getting you the config files you need. A typical command looks something like this:
```
amalgkit config --config test --config_name /PATH/TO/CONFIG_DIR_OF_CHOICE/
```
`--config` is either a curated and filled out set of config files (for example `test`, `plantae` or `vertebrae`) where you may want to modify certain `.config`s to tailor your query,
or it is `base`, which creates a nearly empty set of config files, just containing the formatting instructions for each file. `base` is useful if you want to create your own `.config` files from scratch. 
