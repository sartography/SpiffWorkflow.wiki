# About Spiff Workflow

Spiff Workflow is a workflow engine implemented in pure Python. It is based on the excellent work of the [Workflow Patterns initiative](http://www.workflowpatterns.com/). It's main design goals are the following:

- Directly support as many of the patterns of workflowpatterns.com as possible.
- Map those patterns into workflow elements that are easy to understand by a user in a workflow GUI editor.
- Provide a clean Python API.

You can find a list of supported workflow patterns below.

# General Concept

The process of using Spiff Workflow involves the following steps:

1. Write a workflow specification. A specification may be written using XML ([example](https://github.com/knipknap/SpiffWorkflow/blob/master/tests/SpiffWorkflow/data/spiff/workflow1.xml)), JSON, or Python ([example](https://github.com/knipknap/SpiffWorkflow/blob/master/tests/SpiffWorkflow/data/spiff/workflow1.py)).
2. Run the workflow using the Python API. Example code for running the workflow:

```
from SpiffWorkflow.specs import *
from SpiffWorkflow import Workflow

spec = WorkflowSpec()
# (Add tasks to the spec here.)

wf = Workflow(spec)
wf.complete_task_from_id(...)
```

## Specification vs. Workflow Instance

One critical concept to know about SpiffWorkflow is the difference between a `TaskSpec `and `Task` and the difference between a `WorkflowSpec` and `Workflow`.

In order to understand how to handle a running workflow consider the following process:

```
Choose product -> Choose amount -> Produce product A
                              `--> Produce product B
```

As you can see, in this case the process resembles a simple tree. _Choose product_, _Choose amount_, _Produce product A_, and _Produce product B_ are all specific kinds of _task specifications_, and the whole process is a _workflow specification_.

But when you execute the workflow, the path taken does not necessarily have the same shape. For example, if the user chooses to produce 3 items of product A, the path taken looks like the following:

```
Choose product -> Choose amount -> Produce product A
                              |--> Produce product A
                              `--> Produce product A
```

This is the reason why you will find two different categories of objects in Spiff Workflow:

- __Specification objects__ (WorkflowSpec and TaskSpec) represent the workflow definition, and
- __derivation tree objects__ (Workflow and Task) model the task tree that represents the state of a running workflow.

## Defining a Workflow

The WorkflowSpec and TaskSpec classes are used to define a workflow. SpiffWorkflow has many types of TaskSpecs: Join, Split, Execute, Wait, and all others are derived from TaskSpec. The specs can be serialized and deserialized to a variety of formats.

A WorkflowSpec is built by chaining TaskSpecs together in a tree. You can either assemble workflow using Python objects (see the example linked above), or by loading it from XML such as follows:

```
from SpiffWorkflow.storage import XmlSerializer

serializer = XmlSerializer()
xml_file = 'my_workflow.xml'
xml_data = open(xml_file).read()
spec = serializer.deserialize_workflow_spec(xml_data, xml_file)
...
```

(Passing the filename to the deserializer is optional, but improves error messages.)

For a full list of all TaskSpecs see the [SpiffWorkflow.specs](https://github.com/knipknap/SpiffWorkflow/tree/master/SpiffWorkflow/specs) module. All classes have full API documentation. To understand better how each individual subtype of TaskSpec works, look at [the workflow patterns](http://www.workflowpatterns.com) web site; especially the flash animations showing how each type of task works.

_Note: The TaskSpec classes named "ThreadXXXX" create logical threads based on the model in http://www.workflowpatterns.com. There is no Python threading implemented._

## Running a workflow

To run the workflow, create an instance of the _Workflow_ class as follows:

```
from SpiffWorkflow import Workflow

spec = ... # see above

wf = Workflow(spec)
...
```

The _Workflow_ object then represents the state of this particular instance of the running workflow. In other words, it includes the derivation tree and the data, by holding a tree that is composed of _Task_ objects.
All changes in the progress or state of a workflow are always reflected in one (or more) of the _Task_ objects. Each Task has a _state_, and can hold _data_.

Hint: To visualize the state of a running workflow, you may use the `Workflow.dump()` method to print the task tree to stdout.

Some tasks change their state automatically based on internal or environmental changes. Other tasks may need to be triggered by you, the user. The latter kind of tasks can, for example, be completed by calling

```
wf.complete_task_from_id(...)
```

## Understanding the task states

The following task states exist:

![state-diagram.png](https://github.com/knipknap/SpiffWorkflow/raw/master/doc/figures/state-diagram.png)

The states are reached in a strict order and the lines in the diagram show the possible state transitions.

The order of these state transitions is violated only in one case: A _Trigger_ task may add additional work to a task that was already COMPLETED, causing it to change the state back to FUTURE.

- __MAYBE__ means that the task will possibly, but not necessarily run at a future time. This means that it can not yet be fully determined as to whether or not it may run, for example, because the execution still depends on the outcome of an ExclusiveChoice task in the path that leads towards it.

- __LIKELY__ is like MAYBE, except it is considered to have a higher probability of being reached because the path leading towards it is the default choice in an ExclusiveChoice task.

- __FUTURE__ means that the processor has predicted that this this path will be taken and this task will, at some point, definitely run. (Unless the task is explicitly set to CANCELLED, which can not be predicted.) If a task is waiting on predecessors to run then it is in FUTURE state (not WAITING).

- __WAITING__ means _I am in the process of doing my work and have not finished. When the work is finished, then I will be READY for completion and will go to READY state_. WAITING is an optional state.

- __READY__ means "the preconditions for marking this task as complete are met".

- __COMPLETED__ means that the task is done.
 
- __CANCELLED__ means that the task was explicitly cancelled, for example by a CancelTask operation.

## Associating data with a workflow
 
The difference between _specification objects_ and _derivation tree objects_ is also important when choosing how to store data in a workflow. Spiff Workflow supports storing data in two ways, both of which are not to be confused with their Python equivalents.

- __Properties__ are stored in the TaskSpec object. In other words, if a task causes a property to change, that change is reflected to all other instances in the derivation tree that use the TaskSpec object.
- __Attributes__ are local to the Task object, but are carried along to the children of each Task object in the derivation tree.

# Developer's details

A `derivation tree` is created based off of the spec using a hierarchy of Task objects (not TaskSpecs,
but each Task points to the TaskSpec that generated it).

Think of a derivation tree as tree of execution paths (some, but not all, of which will end up executing). Each Task object is basically a node in the derivation tree. Each task in the tree links back to its parent (there are no connection objects). The processing is done by walking down the derivation tree one Task at a time and moving the task (and it's children) through the sequence of states towards completion. The states are documented in [Task.py](https://github.com/knipknap/SpiffWorkflow/blob/master/SpiffWorkflow/Task.py|the code).

You can serialize/deserialize specs and open standards like OpenWFE are supported (and others can be coded in easily). You can also serialize/deserialize a running workflow (it will pull in its spec as
well).

Another important distinction is between properties and attributes. Properties belong to TaskSpecs. They are static at run-time and belong to the design of the workflow. Attributes are dynamic and assigned to
Tasks (nodes in the execution path).

There's a decent eventing model that allows you to tie in to and receive events (for each task, you can get event notifications from its TaskSpec). The events correspond with how the processing is going in the derivation tree, not necessarily how the workflow as a whole is moving. See [TaskSpec.py](https://github.com/knipknap/SpiffWorkflow/blob/master/SpiffWorkflow/specs/TaskSpec.py) for docs on events.

You can nest workflows (using the SubWorkflowSpec).

The serialization code is done well which makes it easy to add new formats if we need to support them.

# Other documentation

__API documentation__ is currently embedded into the Spiff Workflow source code and
currently not yet made available in a prettier form.

If you need more help, please drop by our [mailing list](http://groups.google.com/group/spiff-devel/).

# Supported Workflow Patterns

*Hint: All examples are located [here](https://github.com/knipknap/SpiffWorkflow/blob/master/tests/SpiffWorkflow/data/spiff/).*

## Control-Flow Patterns

1. Sequence [control-flow/sequence.xml]
2. Parallel Split [control-flow/parallel_split.xml]
3. Synchronization [control-flow/synchronization.xml]
4. Exclusive Choice [control-flow/exclusive_choice.xml]
5. Simple Merge [control-flow/simple_merge.xml]
6. Multi-Choice [control-flow/multi_choice.xml]
7. Structured Synchronizing Merge [control-flow/structured_synchronizing_merge.xml]
8. Multi-Merge [control-flow/multi_merge.xml]
9. Structured Discriminator [control-flow/structured_discriminator.xml]
10. Arbitrary Cycles [control-flow/arbitrary_cycles.xml]
11. Implicit Termination [control-flow/implicit_termination.xml]
12. Multiple Instances without Synchronization [control-flow/multi_instance_without_synch.xml]
13. Multiple Instances with a Priori Design-Time Knowledge [control-flow/multi_instance_with_a_priori_design_time_knowledge.xml]
14. Multiple Instances with a Priori Run-Time Knowledge [control-flow/multi_instance_with_a_priori_run_time_knowledge.xml]
15. Multiple Instances without a Priori Run-Time Knowledge [control-flow/multi_instance_without_a_priori.xml]
16. Deferred Choice [control-flow/deferred_choice.xml]
17. Interleaved Parallel Routing [control-flow/interleaved_parallel_routing.xml]
18. Milestone [control-flow/milestone.xml]
19. Cancel Task [control-flow/cancel_task.xml]
20. Cancel Case [control-flow/cancel_case.xml]
21. _NOT IMPLEMENTED_
22. Recursion [control-flow/recursion.xml]
23. Transient Trigger [control-flow/transient_trigger.xml]
24. Persistent Trigger [control-flow/persistent_trigger.xml]
25. Cancel Region [control-flow/cancel_region.xml]
26. Cancel Multiple Instance Task [control-flow/cancel_multi_instance_task.xml]
27. Complete Multiple Instance Task [control-flow/complete_multiple_instance_activity.xml]
28. Blocking Discriminator [control-flow/blocking_discriminator.xml]
29. Cancelling Discriminator [control-flow/cancelling_discriminator.xml]
30. Structured Partial Join [control-flow/structured_partial_join.xml]
31. Blocking Partial Join [control-flow/blocking_partial_join.xml]
32. Cancelling Partial Join [control-flow/cancelling_partial_join.xml]
33. Generalized AND-Join [control-flow/generalized_and_join.xml]
34. Static Partial Join for Multiple Instances [control-flow/static_partial_join_for_multi_instance.xml]
35. Cancelling Partial Join for Multiple Instances [control-flow/cancelling_partial_join_for_multi_instance.xml]
36. Dynamic Partial Join for Multiple Instances [control-flow/dynamic_partial_join_for_multi_instance.xml]
37. Acyclic Synchronizing Merge [control-flow/acyclic_synchronizing_merge.xml]
38. General Synchronizing Merge [control-flow/general_synchronizing_merge.xml]
39. Critical Section [control-flow/critical_section.xml]
40. Interleaved Routing [control-flow/interleaved_routing.xml]
41. Thread Merge [control-flow/thread_merge.xml]
42. Thread Split [control-flow/thread_split.xml]
43. Explicit Termination [control-flow/explicit_termination.xml]

## Workflow Data Patterns

1. Task Data [data/task_data.xml]
2. Block Data [data/block_data.xml]
3. _NOT IMPLEMENTED_
4. _NOT IMPLEMENTED_
5. _NOT IMPLEMENTED_
6. _NOT IMPLEMENTED_
7. _NOT IMPLEMENTED_
8. _NOT IMPLEMENTED_
9. Task to Task [data/task_to_task.xml]
10. Block Task to Sub-Workflow Decomposition [data/block_to_subworkflow.xml]
11. Sub-Workflow Decomposition to Block Task [data/subworkflow_to_block.xml]

## Specs that have no corresponding workflow pattern on workflowpatterns.com

- Execute - spawns a subprocess and waits for the results
- Transform - executes commands that can be used for data transforms
- Celery - executes a Celery task (see http://celeryproject.org/)
