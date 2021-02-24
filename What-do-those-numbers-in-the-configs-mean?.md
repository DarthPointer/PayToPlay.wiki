## The basics

There are 2 sliders can be found in the PAW menu of an egine in editor. The numbers from config how the sliders affect engine stats. The player chooses extraBurnTimePercent and extraIgnitionsPercent.

- topBaseRatedTime - the minimal and default rated burn time in seconds at maximum reliability progress.

- topMaxRatedTime - the maximum of rated time you can set at maximum reliability progress.

- maxCostRatedTimeCoeff - determines cost penalty based on extra duration. Linear groth based on chosen extra burn time percent. CostRatedTimePenalty = baseCost * maxCostRatedTimeCoeff * extraBurnTimePercent / 100

- maxMassRatedTimeCoeff - the same but for part's mass.

- maintenanceAtRatedBurnCoeff - makes maintenance cost (baseCost + costRatedTimePenalty) * maintenanceAtRatedBurnCoeff * (usedBurnTime / setRatedTime)

- numbers for ignitions do the same things. Ignitions do not cost anything to restore and do NOT affect calculations of burn time related values. Setting baseIgnitions to -1 turns off ignition-related stuff.

- ignitionIssuesChanceScale is to tweak down chance of failures connected with ignition for particular engines. It multiplies "luck test success thresholds". Uptweaking the issues chance is STRONGLY NOT RECOMMENDED, so keep this number between 0 and 1. Provided configs set it to 0.1 for SRB-tagged engines (P2P's autopatch by tag system).

- subtractResourcesCost is used for engines with resources that "affect default cost" (stock's logic "we determine full cost and resources decrease the cost on being used"), relevant for Twin-Boar and SRBs.

- subjectToProgress is bool. True is default, set it to false to make chosen engine not use reliability progress system (in other words - start at full reliability). Provided configs set the sTP = false for SRBs and long-burnt engines (ion and nuclear).

- engineModelId can be set to a non-empty string to override default behavior that uses part's name as modelId to track the reliability progress.

## Multimode engines

There is a special way to treat engines with a stock switching module. If an engine has two modules for different modes and a stock switcher, you can define some values in the EngineDecay module. There are three lists - decayRates (float), ignitionsUsage ("bool") and ignitionsOnSwitch ("bool"). The separator is ';'.

- decayRates shows how fast the engine gets outworn when running a certain mode ("1; 2" makes the primary mode use "one sec" of "burn time" per second, while the second causes a twice faster decay)

- ignitionsUsage determines which modes consume ignitions on starting and will not be available if the engine is stopped and 0 ignitions left (0; 1 makes the primary mode "non-ignited", the secondary consumes ignition if turned on after the engine has been STOPPED)

- ignitionsOnSwitch determines if switching the modes while RUNNING the engine takes an ignition (1; 0 makes switching from primary to secondary consume an ignition while switching back does not do it).

- maxIgnitionRestoreCoeff determines how much money will it take to restore ignitions. The "coeff" is multiplied by base engine cost + cost for extra ignitions. Setting extra ignitions you make the engine heavier and more expensive, full ignition restoring cost grow but (with default configs) each ignition cheaper (you pay only for used ignitions when restoring).

- maxFailureFixCostCoeff limits how much you will have to pay to bring the engine back into working condition after a failure (above the regular maintenance for burn time). Multiplied by full engine cost (base + extra ignitions and burn time "penalties"). Minimum failure fixing cost is half the max. 

## SRBs and other engines with no failures while burning

Set topBaseRatedTime to "-1" and baseIgnitions NOT to "-1", useSRBCost = true. It will switch off failures while burning, keep ignition faiures on and use a different maintenance cost model (a must since we have no rated time). It sets maintenance cost to the one of "rated burn" if the engine has been ignitied for once at least. For usual SRBs reignition does no sense. Modules with baseIgnitions equal to maxIgnitions remove ignition-related stuff from the PAW. Setting both to "1" makes you pay for each reuse.