### Collections ###
### Signal quantity ###
#### Constant signal quantity on input ####
**Description**: specify how many instances of a given input signal are required to fire a process. 

**Example**:
```
processes: {
  "name": "Sqr"  
  "ins": [ "square:3" ]
  ...
}
```
**Semantics**: process `Sqr` needs 3 instances of signal `square` to fire.

#### Variable signal quantity ####
**Description**

**Example**:
```
processes: {
  "name": "FileListGenerator",  
  "outs": [ "file:fileCount" ]
  ...
}, {
  "name": "FileProcessor",  
  "ins": [ "file:fileCount" ]
  ...
}
...
signals: {
  "name": "fileCount",
  "control": "count"
}
...
```
Semantics: when process `FileListGenerator` produces one or more `file` signals, it will also emit the `fileCount` control signal which passes the quantity of `file` signals to the `FileProcessor` process. Consequently, `FileProcessor` will fire only after having received the specified quantity of the `file` signals. 

### Control signals ###
**Description**

**Example**:
```
TODO
```

**Semantics**:

### Sticky inputs ###
**Description**

**Example**:
```
TODO
```

**Semantics**:

### Firing interval ###
**Description**

**Example**:
```
TODO
```

**Semantics**:

### Parallelism ###
**Description**

**Example**:
```
TODO
```

**Semantics**:
