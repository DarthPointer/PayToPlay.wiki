Let us see how to make reliability progress of an engine model to affect progress of "AnotherModel". Patch EngineDecay module handling our model to have a SIBLINGS subnode. This subnode is used to define outcoming sibling connections and their coefficients. Add there a value AnotherModel = [number from 0 to 1] to make our model progress affect AnotherModle progress with given coefficient.

The coefficient determins how close our sibling catches up with our progress. For example, setting it to 0.5 makes our sibling to be updated to have only half of our progress from minimum to maximum while coeff 1 makes siblings progress be the same as ours after we improve.

Sibling Reliability Progress only takes effect if it improves target's reliability.

In order to make our sibling affect us, configure it the same way: SIBLING subnode and our modelId value with coefficient you wish. Note that you can use different coefficients on the "back" connection or not define it at all causing the connection being uneven or one-way.

Each module can have as many connections defined as you want.

This results into defining an oriented graph of engine models with weighted connections. If you don't understand the last phrase, ignore it.