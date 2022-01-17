## In the `maincpp.cpp` code the following functionalities exist:

**The following two functions generate problem parameters randomly based on the details specified in `Input.csv`: **

* `testDataGenerator.GenerateAndTestProblemsWithKR()`
* `testDataGenerator.GenerateAndTestProblemsNoKR()`

By implementing the following steps: 
   * Generating random problem instances 
   * Writing problem instance files in folder `InstancesSAA`
   * Generating Exact Models with KR > 0:
        * WriteExactModelsInGamsWithKRIPOPT in folder `InstancesExactGamsWithKRIPOPT` : This will generate gams codes for solving the problem 
          optimally using IPOPT solver.
        * WriteExactModelsInGamsWithKRConopt in folder `InstancesExactGamsWithKRConopt`: This will generate gams codes for solving the problem 
          optimally using Conopt solver.
        * WriteExactModelsInGamsWithKRLindoglobal in folder `InstancesExactGamsWithKRLindoglobal`: This will generate gams codes for solving 
          the problem optimally using Lindoglobal solver.
        * WriteExactGAMSBatchFile in folder InstancesExactGamsWithKRIPOPT`: This will generate gams codes for running gams codes generated in 
          the previous steps in batch.
   * Generating SAA Models to be solved by gams:
        * WriteSAAModelsInGams in folder `InstancesSAA`
        * WriteSaaGAMSBatchFile in folder InstancesSAA`
        * WriteSaaGAMSBatchBatchFile in folder `InstancesSAA`
   * Write Models in gams to solve the problem using the Iterative Heuristic Solution Approach:
        * WriteHeuristicModelsGamsWithKR_ApproximateIterative in folder `InstancesHeuristic`
        * WriteApproxHeuristicGAMSBatchFile in folder `InstancesHeuristic`

** The following function ** 

* `testDataGenerator.SenesitivityAnalysisWithSAA()`