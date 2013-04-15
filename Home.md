### Regular task
This is the default task behavior. A regular task (i) waits for all data inputs;(ii) once they arrive, invokes the task function; (iii) emits all data outputs which are supposed to be returned by the function. A regular task may have a control output to which a signal is emitted after the task is finished and signals to all data inputs have been emitted.  
[[task-regular.png|align=left]]

### Serial foreach
description
[[task-foreach.png]]

### Splitter
description
[[task-splitter.png]]

###Sticky service
description
[[task-stickyservice.png]]