### Regular task
This is the default task behavior. A regular task (i) waits for all data inputs;(ii) once they arrive, invokes the task function; (iii) emits all data outputs which are supposed to be returned by the function. A regular task MAY have a control output to which a signal is emitted after the task is finished and signals to all data inputs have been emitted.  
[[task-regular.png|align=left]]

### Serial foreach
A serial foreach task waits for all its data inputs one-by-one, in sequence. When the currently awaited data input arrives, the function is passed this input and invoked, its result is emitted to the corresponding data output, and the task waits for the next data input, or finishes execution if all data inputs have been processed. The task  specification MUST contain the same number of data inputs and outputs which must be assigned to the first N input/output ports (assuming N is the number of all data ins/outs). A serial foreach task MAY have a control output to which a signal is emitted after emitting all data outputs and right before the task finishes execution.

[[task-foreach.png]]

### Splitter
The  splitter task consumes a single data input and emits a sequence of data outputs. Typically the splitter is used for splitting the input into chunks, but this is not necessary: any other function which fits this general behavior (single input - sequence of outputs) is possible. 

[[task-splitter.png]]

**Inputs**:
* MUST have exactly ONE data port (data to be splitted); it MUST be the first input port
* MUST have control NEXT port (triggers emission of the next chunk)
* MAY have control DONE port (commands the task to finish execution immediately after processing of the current chunk is finished)

**Outputs**:
* MUST have exactly ONE data port (emits consecutive chunks of input); it must be the 1st output port
* MAY have control NEXT port (emitted after a chunk is emitted to the data port)
* MUST have control DONE port (emitted when there no more chunks)

**Function**:
* Each invocation of f(x) should return the next chunk of data x or null if there are no more chunks
* The task does not specify how to split the data - it's baked into the the function (e.g. split file into lines, collection into items, etc.)
* In the future, the engine will inject a second parameter to the function: the current chunk number to be returned ('i'), to facilitate stateless implementations of the splitting function. 
 
###Sticky service
description
[[task-stickyservice.png]]