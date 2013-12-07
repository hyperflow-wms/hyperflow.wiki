### Streaming Map/Reduce ###
The following workflow works continuously and performs a Map/Reduce analysis of tweets about Krakow. 
[[wf-mapreduce.png]]

The first task of the workflow is a **source** task: it has no input signals, just regularly emits output signals -- recent tweets about Krakow retrieved via Twitter search API. To this end, the task is configured with attribute `firingInterval: 15000` which tells the engine to fire the task every 15 seconds. 

### Grep File ###
[[wf-grepfile.png]]