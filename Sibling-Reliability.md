Let us see how to make reliability progress of an engine model "Model" to affect progress of "AnotherModel". Create a root node ``ENGINE_SIBLING_RELIABILITY``. It should contain a value ``engineModelId = Model`` and a ``SIBLINGS`` subnode. The ``SIBLINGS`` subnode should contain the list of models our "Model" will affect. For "AnotherModel" we add a value ``AnotherModel = x`` in the ``SIBLINGS`` subnode. X stands for connection strength.

The strength determins how close our sibling catches up with our progress. For example, setting it to 0.5 makes our sibling to be updated to have only half of our progress from minimum to maximum while coeff 1 makes siblings progress be the same as ours after we improve.

Sibling Reliability Progress only takes effect if it improves target's reliability.

In order to make our sibling affect us, configure it the same way: ``ENGINE_SIBLING_RELIABILITY`` node and with ``engineModleId = AnotherModel`` and a ``Model`` value in its ``SIBLING`` subnode. Note that you can use different coefficients on the "back" connection or not define it at all causing the connection being uneven or one-way.

Each module can have as many connections defined as you want.

This results into defining an oriented graph of engine models with weighted connections. If you don't understand the last phrase, ignore it.