**STRUCTURE**
- UPDATE: Switch from KDTree distance check to chunk noise threshold adjacency check on structure generation

**BUGFIXES**
- BUGFIX: Fixed a critical database issue resulting from possible simultaneous access to SQL-Connection Object, causing error spam or possible server crash resulting in loss of data (Continuing to monitor)
- BUGFIX: ChunkBound objects were not removed properly if they were not loaded
- BUGFIX: Item tags were not assigned properly