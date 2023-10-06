## Suave & Anoma

In Anoma we have a notion of partial solving where solvers will match partial transactions until there is a fully balanced transaction which is then sent to Typhon for consensus and execution.

In Suave you may have a notion of bundle merging where executors will merge bundles until there is a competitive block which is then sent to the particular domain. An Ethereum block for example.

>Today, builders build entire blocks for Ethereum. In the long-run, SUAVE’s ultimate goal is to have this network of executors building blocks collaboratively, “snowballing” into building a full block. One executor can build a portion of an encrypted block, then another can add on more transactions, and so on. This collaboration is how to get fully DBB.

### Comparison

I think these similarities highlight the key conceptual overlaps between the two projects



| Anoma     | SUAVE  |
|-----------|--------|
| Solver| Executor|
| Partial transaction| Bundle | 
| Partial Solving  |Bundle Merging|



As Suave's builder market is an instance of an executor within the executor market, Anoma's partial solving markets are instances of solvers within the solver market.

Both Suave and Anoma aim to offer programmable privacy with cryptography and TEEs.


### Synthesis
Basically, have Suave execution nodes act as solvers in Anoma and the other way as well. This is one way the two protocol could interact. 