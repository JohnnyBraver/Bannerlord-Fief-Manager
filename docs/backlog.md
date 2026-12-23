# Development backlog

These are proposals and investigation notes. Reproduce reported behavior on a copied save before changing the implementation.

## Check construction reserve deposits

Fief Manager calculates the shortfall in `CalculateBoostDeposit`. The
[Core executor](https://github.com/JohnnyBraver/Bannerlord-Automation-Core/blob/SettlementAutomationCore-v0.7.2/SettlementAutomationCore/SubModule.cs#L514-L515)
debits the hero via `GiveGoldAction` and increments `town.BoostBuildingProcess`
directly. Check whether the game exposes a native action for the second step. Compare a manual deposit with an automated one in the same owned
settlement. Record starting gold, planned amount, actual debit, reserve,
queue state and any game events. Check minimum and surplus phases,
a second visit and save/reload. Include a capped reserve and insufficient
gold. Confirm the planner requests only the shortfall. If the transfer
bypasses required game behavior, address execution in Automation Core.
