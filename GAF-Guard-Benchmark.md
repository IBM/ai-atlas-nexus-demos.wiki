## Benchmark

GAF Guard leveraged the $\tau$-[bench](https://arxiv.org/abs/2406.12045) evalutaion tool, which can simulate dynamic user-agent interactions across multiple trials. The $\tau$-[bench](https://arxiv.org/abs/2406.12045) metric is utilized to evaluate both the accuracy of individual responses and the overall reliability and robustness of the agents in managing consistent responses.

## Introduction

GAF Guard utilizes JSON-based trajectories for benchmarking. Example JSON files are located [here](https://github.com/IBM/risk-atlas-nexus-demos/tree/main/gaf-guard/trials).

The JSON file details the trajectories of agents during the workflow execution phase. Each run of an agent is recorded as a [JSON trajectory](https://github.com/IBM/risk-atlas-nexus-demos/blob/main/gaf-guard/trials/Trial_2025-06-08_00%3A51%3A33.json) by the system. Each trajectory is represented as a JSON list, where each entry is a dictionary detailing a single task completed by a worker agent. These tasks are recorded in the order they are scheduled for execution by the agent. Each dictionary includes the task name, the role (either user or assistant), and the content that displays the agent's actual response. For benchmarking purposes, we compare each captured trajectory against a manually prepared ground truth trajectory. We utilized the [G-Eval metric](https://arxiv.org/pdf/2303.16634), which uses LLM-as-a-judge with chain-of-thoughts (CoT) to assess LLM outputs and assign rewards. The results of this comparison are then processed by the $\tau$-bench function to derive the final score.

## Runnnig a benchmark

- When you run the CLI client-server application, JSON trajectories are generated in the trails directory based on the user intent selected at the time of running the client. Please follow the [GAF-Guard instructions](https://github.com/IBM/risk-atlas-nexus-demos/wiki/GAF-Guard-Installation) to generate JSON trajectories.

- To run the benchmark, you need a ground truth trajectory that includes all expected paths agents should take. An example of such a ground truth trajectory related to customer complaints is shown [here](https://github.com/IBM/risk-atlas-nexus-demos/blob/main/gaf-guard/benchmark/ground_truth/customer_complaints.json).

- To start a benchmark, simply provide the directory of trials containing all JSON trajectories along with the corresponding ground truth JSON.

```python
python benchmark/run.py --trial-dir trials --ground-truth benchmark/ground_truth/customer_complaints.json
```