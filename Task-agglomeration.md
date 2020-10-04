Task agglomeration allows for submitting groups of tasks for execution. This may be particularly useful for small tasks for which job creation time is comparable to job execution time. HyperFlow provides a generic [job buffering]() mechanism which can be used to implement task agglomeration in a particular computing infrastructure. Currently it is implemented for Kubernetes clusters:
* [k8sCommand](https://github.com/hyperflow-wms/hyperflow/blob/master/functions/kubernetes/k8sCommand.js) function uses job buffering to submit multiple jobs as a single Pod (Kubernetes Job)
* [HyperFlow job executor](https://github.com/hyperflow-wms/hyperflow-job-executor) can execute [arrays of jobs](https://github.com/hyperflow-wms/hyperflow-job-executor#running-jobs) (sequentially)

Job agglomeration is configured as follows:
```
workflow.config.jobAgglomerations.json:

[
  {
    "matchTask": ["mProjectPP"],
    "size": 6,
    "timeoutMs": 3000
  },
  {
    "matchTask": ["mDiffFit"],
    "size": 6,
    "timeoutMs": 3000
  },
  {
    "matchTask": ["mBackground"],
    "size": 6,
    "timeoutMs": 3000
  }
]
```

This configuration sets rules for agglomeration of different types of jobs. For example, groups of `mProjectPP` jobs will be submitted as soon as they reach size of 6, or 3 seconds pass, whichever comes first.

The following example shows execution trace of a Montage2 workflow size 1.0 (4400+ jobs) with and without agglomeration.   
