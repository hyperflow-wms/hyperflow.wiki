Let us study a simple workflow which demonstrated the concept of task types and the workflow format accepted by the engine. The workflow, shown below, computes a sum of squares of three numbers. It is composed of two tasks: the first one computes the squares and is of type **foreach**: this means that for each of its data inputs, it invokes the function, and emits the result to the corresponding data output. The second task is a "regular" one (type **task**) which means that it waits for all data inputs, feeds them to the function, and emits all data outputs. 

[[wf-sqrsum.png]]

``
{
    "name": "Wf_sqrsum",
    "functions": [ {
        "name": "add",
        "module":"functions"
    }, {
        "name": "sqr",
        "module":"functions"
    } ],
    "tasks": [ {
        "name": "Sqr",
	"type": "foreach",
        "function": "sqr",
        "ins": [ 0, 1, 2 ],
        "outs": [ 3, 4, 5 ]
    }, {
        "name": "Add",
	"type": "task",
        "function": "add",
        "ins": [ 3, 4, 5 ],
        "outs": [ 6 ]
    } ],
    "data": [ {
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
    "ins": [ 0, 1, 2 ],
    "outs": [ 6 ]
}
``

