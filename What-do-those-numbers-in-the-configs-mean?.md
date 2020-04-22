There are 2 sliders can be found in PAW menu of an egine in editor. The numbers from config how the sliders affect engine stats. The player chooses extraBurnTimePercent and extraIgnitionsPercent.

- baseRatedTime - the minimal and default rated burn time in seconds.

- maxRatedTime - the maximum of rated time you can set.

- maxCostRatedTimeCoeff - determines cost penalty based on extra duration. Linear groth based on chosen extra burn time percent. CostRatedTimePenalty = baseCost * maxCostRatedTimeCoeff * extraBurnTimePercent / 100

- maxMassRatedTimeCoeff - the same but for part's mass.

- resourceExcessCoeff - determines when engine fails with 100% chance. It is (1 + resiurceExcessCoeff) * setRatedTime (see it in the PAW).

- resourceCostReatio - determines maintenance cost for fully deprived engine. It means that you will have to pay (costPenaltyForBurnTime + baseCost) * resourceCostRatio provided that you recover an engine that has been burnt for "you die" time.

- nuumbers for ignitiond do the same things. Ignitions do not cost anything to restore and do NOT affect calculations of burn time related values.