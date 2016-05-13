# config.py

This is the basic configuration class.
It is a singleton-class so it has a special usage.

## Usage

Import it as early as possible:

```python
from config import CrawlerConfig
```

First instanciation:
_The class must only be instanciated once. So it has to be instanciated at the beginning of the program itself. Afterwards this one step is not neccessary anymore and will result in a warning._

```python
cfg = CrawlerConfig.get_instance()
cfg.setup(<FILEPATH>)
```

Further usage (in any file that is called after the first instanciation):
```python
cfg = CrawlerConfig.get_instance()
```

## Methods

### get_instance()

Get the instance of the config-class.
This is a singleton-class so `CrawlerConfig.get_instance()` is the right way to instanciate this class.

### setup(_filepath_)

The basic setup of the config file: Reading the file and parsing it to the intern object.

### config()

Get a deep-copy of the config-form.
Returns 2-dimensional dict.

```python
config = cfg.config()

config[<section>][<option>] = <value>
```

### section(_section_)

Gets a copy of a section.
Returns a 1-dimensional dict.

```python
section = cfg.section(<section>)
section[<option>] = <value>
```

### set_section(_section_)

Sets the current section to get options out of it.

### option(_option_)

Requires set_section to be called before.

```python
cfg.set_section(<section>)
option = cfg.option(<option>)

# option == <value>
```
