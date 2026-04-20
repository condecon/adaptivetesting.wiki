# simulation Module

### *class* adaptivetesting.simulation.Simulation(test: [AdaptiveTest](API-models#adaptivetesting.models.AdaptiveTest), test_result_output: [ResultOutputFormat](API-models#adaptivetesting.models.ResultOutputFormat))

Bases: `object`

This class can be used for simulating CAT.

Args:
: test (AdaptiveTest): instance of an adaptive test implementation (see implementations module)
  test_result_output (ResultOutputFormat): test results output format

#### save_test_results()

Saves the test results to the specified output format.

#### simulate(criterion: [StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion) | list[[StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion)] = StoppingCriterion.SE, value: float | list[float | int] = 0.4)

Runs the adaptive test simulation until the specified stopping criterion or criteria are met.

Args:
: criterion (StoppingCriterion | list[StoppingCriterion]):
  : The stopping criterion or list of criteria to determine when the test should stop.
    Supported values are StoppingCriterion.SE (standard error) and StoppingCriterion.LENGTH (test length).
  <br/>
  value (float | list[float | int]):
  : The threshold value(s) for the stopping criterion. For SE, this is the maximum allowed standard error.
    For LENGTH, this is the maximum number of items administered.

### *class* adaptivetesting.simulation.SimulationPool(adaptive_tests: list[[AdaptiveTest](API-models#adaptivetesting.models.AdaptiveTest)], test_result_output: [ResultOutputFormat](API-models#adaptivetesting.models.ResultOutputFormat), criterion: [StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion) | list[[StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion)] = StoppingCriterion.SE, value: float = 0.4)

Bases: `object`

A pool manager for running multiple adaptive test simulations in parallel.

Args:
: adaptive_tests (list[AdaptiveTest]): List of adaptive test instances to be simulated.
  test_result_output (ResultOutputFormat): Format for outputting test results.
  criterion (StoppingCriterion | list[StoppingCriterion]):
  <br/>
  > Stopping criterion or list of criteria for the simulations.
  <br/>
  value (float): Value associated with the stopping criterion (default is 0.4).

#### start(parallel: bool = True)

Starts the simulation by executing adaptive tests in parallel.

Depending on the operating system, uses either multithreading (on Windows)
or multiprocessing (on other platforms) to run the simulation for each adaptive test.
Progress is displayed using a progress bar.

Note that parallel processing is not supported for the use in jupyter notebooks.
For that, parallel has to be set to False.

Args:
: parallel (bool): process all simulations in parallel. Not supported in jupyter notebooks.
  : Default True.

### adaptivetesting.simulation.setup_simulation_and_start(test: [AdaptiveTest](API-models#adaptivetesting.models.AdaptiveTest), test_result_output: [ResultOutputFormat](API-models#adaptivetesting.models.ResultOutputFormat), criterion: [StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion) | list[[StoppingCriterion](API-models#adaptivetesting.models.StoppingCriterion)], value: float)

Sets up and runs a simulation for an adaptive test, then saves the results.

Args:
: test (AdaptiveTest): The adaptive test instance to be simulated.
  test_result_output (ResultOutputFormat): The format or handler for outputting test results.
  criterion (StoppingCriterion | list[StoppingCriterion]):
  <br/>
  > The criterion used to determine when the simulation should stop.
  <br/>
  value (float):
  : The value associated with the stopping criterion (e.g., maximum number of items, target standard error).
