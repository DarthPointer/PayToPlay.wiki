## True Siblings

Let us see how to make reliability progress of an engine model "Model" to affect progress of "AnotherModel". Create a root node ``ENGINE_SIBLING_RELIABILITY``. It should contain a value ``engineModelId = Model`` and a ``SIBLINGS`` subnode. The ``SIBLINGS`` subnode should contain the list of models our "Model" will affect. For "AnotherModel" we add a value ``AnotherModel = x`` in the ``SIBLINGS`` subnode. X stands for connection strength.

``engineModelId`` defaults to internal partname. You can either find out what is the part's name or set custom Id, using ``engineModelId = MyId`` in confignode of ``EngineDecay`` PartModule (empty value makes the module keep using the default: partname).

The strength determins how close our sibling catches up with our progress. For example, setting it to 0.5 makes our sibling to be updated to have only half of our progress from minimum to maximum while coeff 1 makes siblings progress be the same as ours after we improve.

Sibling Reliability Progress only takes effect if it improves target's reliability.

In order to make our sibling affect us, configure it the same way: ``ENGINE_SIBLING_RELIABILITY`` node and with ``engineModleId = AnotherModel`` and a ``Model`` value in its ``SIBLING`` subnode. Note that you can use different coefficients on the "back" connection or not define it at all causing the connection being uneven or one-way.

Each module can have as many connections defined as you want.

This results into defining an oriented graph of engine models with weighted connections. If you don't understand the last phrase, ignore it.

## Many parts, single model

In some cases multiple parts represent ultimativelly the same engine. You can make them have same reliability in two ways. Either you declare a sibling reliability with strength 1 both ways or you set same ``engineModelId`` for the ``EngineDecay`` PartModules.

## B9PS

Some mods use B9PS to represent different engine models in one part. You can leave the things as is and PayToPlay won't be bothered with models being swithced. But it does not seem to be cool.
If you have engine stats changed with B9PS you may want these variants have different reliability progress. In order to make this, make engine switching B9PS PartModule also affect ``EngineDecay`` module changing the ``engineModelId`` field. **WARNING:** in order to make the switching work consistently, explicitly declare the a for ``engineModelId`` for each variant.

If you want to make these variated models be siblings, see how to make any models siblings above.

Use examples from any of GameData/PayToPlay/Support/*/Siblings.cfg