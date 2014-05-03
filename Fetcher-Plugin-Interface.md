Version 0.9.2 will add a fetcher plugin interface. A plugin can hook to one or more of the following events:

* **fetch_started**() - Triggered immediately after a feed refresh is started. A plugin can use this event to setup everything it needs to its work.
* **entry_parsed**(entry, parsed_entry) - Triggered after new feed entry has been parsed but not yet saved. `entry` is the Peewee object that will be saved into the database (see models' `Entry` class) while the `parsed_entry` is the entry as represented by Feedparser (see http://pythonhosted.org//feedparser/reference.html).
* **fetch_done**(feeds) - Triggered immediately after fetcher has finished to perform a refresh. Note that `feeds` contains a list of all _enabled_ feeds, which may include feeds with zero subscriptions, feeds skipped due to the min_interval parameter, etc. 

**Note**: currently `fetch_started` and `fetch_done` events are not triggered when a new feed is added (and hence fetched) with the web interface. This is a known issue and will be fixed before 0.9.2 ships.

### Hook a plugin function to an event
Use the `@event` decorator to hook a function to a specific fetcher event. 
```python
from coldsweat import *
@event('entry_parsed')
def entry_parsed_handler(entry, parsed_entry):
    # Do your thing
```

### Activate a plugin
Specify the plugins to activate in the `load` parameter in the `plugin` section of your `etc/config` file. The code below loads the `scrubber` and `foo` plugins from the Coldsweat's `plugins` dir. Plugin files must be valid Python modules.
```
...
[plugins]
; Comma separated list of plugins to load
load : scrubber, foo
```
Note that the order used to list plugins is significant. Coldsweat will pass fetcher events to plugins following the plugins declaration order. So, for example, if `scrubber` alters an `entry` object `foo` will receive the same altered version of the entry.

### Example
See `plugins/scrubber.py` for a complete plugin example.