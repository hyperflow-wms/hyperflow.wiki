This simple workflow demonstrates the concept of task types and explains the workflow format accepted by the engine. The workflow, shown below, computes a sum of squares of three numbers. It is composed of two tasks: the first one computes the squares and is of type **foreach**: for each of its data inputs, it invokes the function, and emits the result to the corresponding data output. The second task is a "regular" one (type **task**) which means that it waits for all data inputs, feeds them to the function, and emits all data outputs. 

[[wf-sqrsum.png]]

This workflow expressed in a JSON format consumed by the HyperFlow engine is shown below. This is rather a low-level, "executable" format of the engine, not meant to be written directly by a programmer; rather, it should be generated from a high-level workflow description or a workflow programming language.

```js
{
    "name": "Wf_sqrsum", 
    "functions": [ {  // array of functions used by workflow tasks
        "name": "add",
        "module":"functions" // name of node module which implements the function
    }, {
        "name": "sqr",
        "module":"functions"
    } ],
    "tasks": [ {  // array of tasks
        "name": "Sqr",
	"type": "foreach",
        "function": "sqr",
        "ins": [ 0, 1, 2 ],   // signals consumed by this task (indexes of the "data" array)
        "outs": [ 3, 4, 5 ]   // signals emitted by this task
    }, {
        "name": "Add",
	"type": "task",
        "function": "add",
        "ins": [ 3, 4, 5 ],   // this task consumes signals emitted by the previous task
        "outs": [ 6 ]
    } ],
    "data": [ {  // array of all signals exchanged between tasks
        "name": "arg1"
    }, {
        "name": "arg2"
    }, {
        "name": "arg3"
    }, {
        "name": "sqr1"
    }, {
        "name": "sqr2"
    }, {
        "name": "sqr3"
    }, {
        "name": "sum"
    } ],
    "ins": [ 0, 1, 2 ],  // inputs of the whole workflow
    "outs": [ 6 ]        // outputs of the whole workflow
}
```

