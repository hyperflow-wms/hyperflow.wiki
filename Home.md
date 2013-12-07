HyperFlow provides a simple but powerful model of computation and execution engine for complex workflow applications. In HyperFlow, a workflow is defined as a set of **processes** performing well-defined **functions** and exchanging **signals**.

A simple workflow which computes a sum of squares of three numbers is shown below. It is composed of two processes: the first one computes in parallel the squares, the second one waits for all outputs of the first process, computes the sum, and emits it as a result. Read more about available [[process types|Process-types]], and study other features of the HyperFlow model in [[additional workflow examples|Workflow examples]].

[[wf-sqrsum.png]]

This workflow is expressed in a simple JSON format as follows.

```js
 {
  "name": "Wf_sqrsum",
  "functions": [ {         // functions used by workflow processes
    "name": "add",
    "module":"functions"
  }, {
    "name": "sqr",
    "module":"functions"
  } ],
  "processes": [ {         // processes of the workflow
    "name": "Sqr",
    "type": "foreach",
    "function": "sqr",
    "ins":  [ "arg1", "arg2", "arg3" ], // signals consumed by this process
    "outs": [ "sqr1", "sqr2", "sqr3" ] // signals emitted by this process
  }, {
    "name": "Add",
    "type": "dataflow",
    "function": "add",
    "ins": [ "sqr1", "sqr2", "sqr3" ],
    "outs": [ "sum" ]
  } ],
  "signals": [ {
    "name": "arg1",
    "data": [ { "value": 1 } ] // optional signal instances -- will be emitted upon workflow start
  }, {
    "name": "arg2",
    "data": [ { "value": 2 } ]
  }, {
    "name": "arg3",
    "data": [ { "value": 3 } ]
  }, {
    "name": "sqr1",
  }, {
    "name": "sqr2",
  }, {
    "name": "sqr3",
  }, {
    "name": "sum",
  } ],
  "ins": [ "arg1", "arg2", "arg3" ],
  "outs": [ "sum" ]
}
```