### Streaming Map/Reduce ###
The following workflow works continuously and performs a Map/Reduce analysis of tweets about Krakow. 
[[wf-mapreduce.png]]

The first process of the workflow is a **source** process: it has no input signals, just regularly emits output signals -- recent tweets about Krakow retrieved via Twitter search API. To this end, the process is configured with attribute `firingInterval: 15000` which tells the engine to fire the process every 15 seconds. The process is actually defined as dataflow: 

```js
{
  "name": "TwitterSource",
  "type": "dataflow",
  "function": "twitterSource",
  "firingInterval": 15000,
  "ins": [ ],
  "outs": [ 0 ]
}
```

### Grep File ###
[[wf-grepfile.png]]