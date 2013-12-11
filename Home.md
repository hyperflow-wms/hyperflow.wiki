HyperFlow provides a simple but powerful model of computation and execution engine for complex workflow applications. In HyperFlow, a workflow is defined as a set of **processes** performing well-defined **functions** and exchanging **signals**.

A simple workflow which computes a sum of squares of three numbers is shown below. It is composed of two processes: the first one computes in parallel the squares, the second one waits for all outputs of the first process, computes the sum, and emits it as a result. Read more about available [[process types|Process-types]], and look at [[additional workflow examples|Workflow examples]] to learn more about the HyperFlow workflow model.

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
    "type": "foreach",     // process type determines its behavior
    "function": "sqr",
    "ins":  [ "arg1", "arg2", "arg3" ], // signals consumed by this process (names or indexes of array 'signals' are allowed)
    "outs": [ "sqr1", "sqr2", "sqr3" ]  // signals emitted by this process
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

The two functions used in the workflow are shown below. A function receives the input signals in the ``ins`` array, and the information about output signals in the ``outs`` array. The ``outs`` array should be filled with output data and returned via a callback ``cb``. The engine will automatically convert returned values to signals and send them to their sinks. 

```js
function add(ins, outs, executor, config, cb) {
    var sum=0.0;
    for (var i=0; i<ins.length; ++i) {
        if ("value" in ins[i].data[0]) {
            sum += parseFloat(ins[i].data[0].value);
        }
    }
    outs[0].data = [ { "value": sum } ];
    cb(null, outs);
}

function sqr(ins, outs, executor, config, cb) {
    if (!("value" in ins[0].data[0])) {
        outs[0].data = [ new Error("functions:sqr : no input value provided") ];
    } else {
        var v = parseFloat(ins[0].data[0].value);
        outs[0].data = [ { "value": v * v } ];
    }
    cb(null, outs);
}
```