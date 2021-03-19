# What are workflows?

Workflows can be seen as kind of structured batch operation running in the cluster using on-demand resources.
Workflows are composed by one on one tasks and can be of the following types depending how the tasks are arranged:
- Simple workflow with one task
- Workflow with parallel tasks
- Pipeline workflow with tasks running sequentially
- Simple DAG (pipeline of parallel tasks)

Tasks are Docker container executions managed by the workflows system. Any docker image can be used as a base for a task.


# When do I need a workflow?
- *Use on demand resources*: when the workflow runs it requests the amount of resources (e.g. cpu and memory) in the cluster, and frees the resources as soon it stops. This is usually the case for heavy computations.
- *Specific technological stack*: a computational pipeline can require a specific technological stack and/or a specific (and possibly heavy) set of libraries. The base stack may be different from the one used on the main service (usually a Python Flask application). Even if the base stack is the same adding all the libraries in the main service may not be the best solution
- Make asynchronous long operations

# How to run workflows?
Cloudharness allows to run workflows through [Argo workflows](https://github.com/argoproj/argo-workflows) providing the Argo installation and a Python library to run workflows programmatically.

## High level Operations API

The cloudharness Operations api allows to easily run a workflow from Python.
The pattern to run a workflow is the following:
1. create the tasks
1. Add the tasks to an operation object of the needed type
1. Execute the operation

Simple example of a parallel operation running Python code:

```Python
from cloudharness.workflows import operations, tasks

def f():
    import time
    time.sleep(2)
    print('whatever')

op = operations.ParallelOperation('test-parallel-op-', (tasks.PythonTask('p1', f), tasks.PythonTask('p2', f)))
```

### Operation types
- _SyncOperation_ - returns the result directly with the execute method
  - _DirectOperation_ - runs inside the service container (not on Argo). Does not have practical use other than testing
    - **ResourceQueryOperation**
    - **DataQueryOperation**
  - **DistributedSyncOperation** - waits for the workflow to finish before returning
  - **DistributedSyncOperationWithResults** - returns the result from the workflow. Uses a shared volume and a queue

- _AsyncOperation_ - is made asynchronously in an Argo workflow. The workflow can be monitored during the execution
  - **SingleTaskOperation**
  - _CompositeOperation_
    - **PipelineOperation** - takes a list of tasks running sequentially
    - **ParallelOperation** - takes a list of tasks running in parallel
    - **SimpleDagOperation** - simple Direct-Acyclic-Graph made from pipeline of parallel tasks

### Task Types

## Create A custom task

# How to monitor and debug my workflows?
