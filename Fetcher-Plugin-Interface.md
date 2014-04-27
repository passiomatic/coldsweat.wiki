Version 0.9.2 gained a fetcher plugin interface. A plugin can hook to one or more of the following events:

* **fetch_started**() - Called immediately after a feed refresh is started. A plugin can use this event to setup everything it needs to its work.
* **entry_parsed**(entry, parsed_entry) - Called after new feed entry has been parsed but not yet saved. `entry` is the Peewee object that will be saved into the database (see models' `Entry` class) while the `parsed_entry` is the entry as represented by Feedparser (see http://pythonhosted.org//feedparser/reference.html).
* **fetch_done**(feeds) - Called immediately after fetcher has finished to perform a refresh. Note that `feeds` contains a list of all _enabled_ feeds, which may include feeds with zero subscriptions, feeds skipped due to the min_interval parameter, etc. 

### Hook a plugin function to an event
Use the `@event` function decorator to hook to a particular fetcher event. 
```python
from coldsweat import *
@event('entry_parsed')
def entry_parsed(entry, parsed_entry):
    # Do your thing
```

See `plugins/scrubber.py` for a complete plugin example.