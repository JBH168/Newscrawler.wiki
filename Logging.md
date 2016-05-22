
# Logging

Currently everything will be logged to stdout.
Logging will be correctly setup after the config-setup.

For further information read: [https://docs.python.org/2/library/logging.html](https://docs.python.org/2/library/logging.html)

## Usage

```python
import logging

class Test(object):

  def __init(self):
    self.log = logging.getLogger(__name__)

  def test(self):
    self.log.debug("Debug-Message")
    self.log.info("Info-Message")
    self.log.warn("Warning-Message")
    self.log.error("Error-Message")
    self.log.critical("Critical-Message")
```
