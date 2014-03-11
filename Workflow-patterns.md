##Evaluation of HyperFlow with respect to workflow pattern support (http://www.workflowpatterns.com)##

###Control patterns###

1. Sequence. **Yes**: a signal exchanged between two processes automatically establishes a sequence. 
1. Parallel Split. **Yes**: for example, a `dataflow` process with multiple outputs connected to different processes automatically splits the execution into parallel branches.
1. Synchronization. **Yes**: a `dataflow` process synchronizes all branches of execution associated with its input ports. 
1. Exclusive Choice. **Yes**: this pattern is enabled by a `choice` process whose function evaluates the condition and sets the `condition` flag for one of the output signals. 
1. Simple Merge. **Yes**: both simple and multi-merge can be implemented by having multiple processes produce the same signal to another process (multiple-sources-single-sink, see Multi-Merge pattern below for illustration).
1. Multi-Choice. **Yes**: the `choice` process type enables this pattern.
1. Structured Synchronizing Merge. **Yes**: this pattern is made possible by the `choice` and `join` processes connected with the `merge` control signal. This signal sets the `Nb` and `Nj` parameters of `join` to the number of branches enabled by `choice` in a given firing. This is illustrated in the figure below. 
[[pattern-merge.png]]
1. Multi-Merge. **Yes**: both simple and multi-merge can be implemented by having multiple processes produce the same signal to another process, as illustrated below.
[[pattern-simple-multi-merge.png]]
1. Structured Discriminator. **Yes**: the `join` process with parameters `Nj=1, Nb=# of inputs` enables this pattern. 
1. Blocking Discriminator. **Yes**: same as structured discriminator with additional `next` signal emitted by the `join` process after reset (see Blocking Partial Join for illustration).
1. Cancelling Discriminator. **No**: cancelling of tasks (firings) is not supported at the moment.
1. Structured Partial Join. **Yes**: the `join` process fulfills this pattern with its parameters `Nj` - number of branches to join, `Nb` - number of active branches. 
1. Blocking Partial Join. **Yes**: same as Structured Partial Join with additional `next` signal emitted by the `join` process after reset, as illustrated in the figure below.
[[pattern-blocking-dj.png]]
1. Cancelling Partial Join. **No**: cancelling of tasks (firings) is not supported at the moment.
1. Generalised AND-Join. **Yes**: Dataflow process type naturally fulfills this pattern owing to the mechanism of queuing signals built into the HyperFlow model of computation. 
1. Local Synchronizing Merge. **Yes**: same as Structured Synchronizing Merge (described above). 
1. General Synchronizing Merge. **Not supported**
1. Thread Merge. **Yes**: this pattern can be implemented using a `choice` process, as in the AppEngine image gallery workflow where we need to wait for all image processing 'threads' to finish before we can generate the HTML file. To this end, the `MergePaths` process gets a count of items to be collected
(`pathCnt`) and for every `thumbPath` received, it adds it to a collection, decreases the value `pathCnt`, and emits it to itself. When `pathCnt` reaches 0, the process emits the other signal (`thumbPathList`) signal, concluding the merge.
1. Thread Split. **Yes**: the `parlevel` property of a process enables this pattern, as in the AppEngine image gallery workflow.
1. Multiple Instances without Synchronization
1. Multiple Instances with a Priori Design-Time Knowledge
1. Multiple Instances with a Priori Run-Time Knowledge
1. Multiple Instances without a Priori Run-Time Knowledge
1. Static Partial Join for Multiple Instances
1. Cancelling Partial Join for Multiple Instances
1. Dynamic Partial Join for Multiple Instances
1. Deferred Choice
1. Interleaved Parallel Routing
1. Milestone
1. Critical Section
1. Interleaved Routing
1. Cancel Task 
1. Cancel Case
1. Cancel Region
1. Cancel Multiple Instance Activity
1. Complete Multiple Instance Activity
1. Arbitrary Cycles
1. Structured Loop
1. Recursion
1. Implicit Termination
1. Explicit Termination
1. Transient Trigger
1. Persistent Trigger

###Data patterns###
1. Task Data. **Yes**: all variables defined inside the function of a process (implemented in JavaScript) are only visible by a given process. 
1. Block Data. 
1. Scope Data
1. Multiple Instance Data. **Yes**: all variables defined inside the function of a process (implemented in JavaScript) are private to a given firing of a process. 
1. Case Data. **Yes, partially**: case data can be achieved by defining variables shared by all process functions of a given workflow. However, the recommended way of exchanging data is through signals. 
1. Folder Data
1. Workflow Data
1. Environment Data
1. Data Interaction - Task to Task
1. Data Interaction - Block Task to Sub-Workflow Decomposition
1. Data Interaction - Sub-Workflow Decomposition to Block Task
1. Data Interaction - to Multiple Instance Task
1. Data Interaction - from Multiple Instance Task
1. Data Interaction - Case to Case
1. Data Interaction - Task to Environment - Push-Oriented
1. Data Interaction - Environment to Task - Pull-Oriented
1. Data Interaction - Environment to Task - Push-Oriented
1. Data Interaction - Task to Environment - Pull-Oriented
1. Data Interaction - Case to Environment - Push-Oriented
1. Data Interaction - Environment to Case - Pull-Oriented
1. Data Interaction - Environment to Case - Push-Oriented
1. Data Interaction - Case to Environment - Pull-Oriented
1. Data Interaction - Workflow to Environment - Push-Oriented
1. Data Interaction - Environment to Workflow - Pull-Oriented
1. Data Interaction - Environment to Workflow - Push-Oriented
1. Data Interaction - Workflow to Environment - Pull-Oriented
1. Data Transfer by Value - Incoming. **Yes**: by receiving a signal with a data value. 
1. Data Transfer by Value - Outgoing. **Yes**: by sending a signal with a data value.
1. Data Transfer - Copy In/Copy Out
1. Data Transfer by Reference - Unlocked. **Yes**: data references can be passed in signals instead of actual values. 
1. Data Transfer by Reference - With Lock. **Yes, indirectly**. Support of a mutually accessible data store is considered a separate concern, out of scope of the workflow engine. However, functions can use an external store with a lock mechanism in which workflow processes can share data.
1. Data Transformation - Input. **Yes**: data can be transformed in the process function, before the actual processing. 
1. Data Transformation - Output. **Yes**: data can be transformed in the process function, after the actual processing and right before invoking the callback.
1. Task Precondition - Data Existence
1. Task Precondition - Data Value
1. Task Postcondition - Data Existence
1. Task Postcondition - Data Value
1. Event-based Task Trigger
1. Data-based Task Trigger
1. Data-based Routing. **Yes**: this pattern can be implemented with a `choice` process whose function evaluates a condition based e.g. on input signals and sets the `condition` flag for output signals accordingly. Example: [[Streaming Map/Reduce workflow|Workflow-examples]]. 
