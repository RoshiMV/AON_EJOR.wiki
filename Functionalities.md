## Instance Genration Types:

In the `maincpp.cpp` code the following functionalities exist.

#### Instance Type I

The following two functions generate problem parameters randomly based on the details specified in `Input.csv` for the KR > 0 Scenario:

* `testDataGenerator.GenerateAndTestProblemsWithKR()`
* `testDataGenerator.GenerateAndTestProblemsNoKR()`

By implementing the following steps: 
   1. Generating random problem instances 
   2. Writing problem instance files in folder `InstancesSAA`
   3. Generating Exact Models with KR > 0:

        * WriteExactModelsInGamsWithKRIPOPT in folder `InstancesExactGamsWithKRIPOPT` : This will generate gams codes for solving the problem 
          optimally using IPOPT solver.

        * WriteExactModelsInGamsWithKRConopt in folder `InstancesExactGamsWithKRConopt`: This will generate gams codes for solving the problem 
          optimally using Conopt solver.

        * WriteExactModelsInGamsWithKRLindoglobal in folder `InstancesExactGamsWithKRLindoglobal`: This will generate gams codes for solving 
          the problem optimally using Lindoglobal solver.

        * WriteExactGAMSBatchFile in folder InstancesExactGamsWithKRIPOPT`: This will generate gams codes for running gams codes generated in 
          the previous steps in batch.

   4. Generating SAA Models to be solved by gams:

        * WriteSAAModelsInGams in folder `InstancesSAA`

        * WriteSaaGAMSBatchFile in folder InstancesSAA`

        * WriteSaaGAMSBatchBatchFile in folder `InstancesSAA`

   5. Write Models in gams to solve the problem using the Iterative Heuristic Solution Approach:

        * WriteHeuristicModelsGamsWithKR_ApproximateIterative in folder `InstancesHeuristic`

        * WriteApproxHeuristicGAMSBatchFile in folder `InstancesHeuristic`

#### Instance Type II

The following function generates problem parameters randomly based on the details specified in `Input.csv` for the purpose of doing sensitivity analysis:

* `testDataGenerator.SenesitivityAnalysisWithSAA()`
Similar the above five steps, only the third step is limited to one of the solvers.


#### Instance Type III

The following function generates problem parameters randomly based on the details specified in `Input.csv` for the purpose of calculating statistical Upper Bound for each problem instance:

* `testDataGenerator.UpperBoundEstimateForSAAtest()`

By implementing the following steps: 
   1. Generating random problem instances 
   2. Estimate Statistical Upper Bound

#### Instance Type IV

The following function generates problem parameters randomly based on the details specified in `Input.csv` for the purpose of testing the Heuristic Solution Approach for the KR = 0 Scenario

* `testDataGenerator.TestHeuristicNoKR()`

By implementing the following steps:
   1. Generating random problem instances 
   2. Write Models in gams to solve the problem using the Heuristic Solution Approach for the case of KR = 0

