---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13254
url: https://huggingface.co/papers/2612.13254
arxiv_url: https://arxiv.org/abs/2612.13254
date: 2026-12-10
---

# Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications

Coding agents are increasingly expected to build software from scratch, working from a natural language description of the program and making every design decision themselves. A benchmark in this setting should leave the design to the agent and use unit tests to check the correctness of the code. Existing benchmarks for code generation at the repository level include the module layout or the function signature and types in the input document, or check the correctness of a submission against a reference solution. We introduce Spec2Repo to evaluate the ability of language models to generate code for a software repository across 150 tasks in five programming languages from a behavioral specification and an empty workspace. The test suite contains a total of 16,597 test cases to verify the correctness of a submission through the declared public interface alone, checking requirements individually and across components. Grouping the test cases into the 1,962 capabilities in the dataset, we measure model performance on the benchmark using the functional completion rate (FCR), the fraction of capabilities that pass all test cases. A large-scale evaluation of six frontier language models on Spec2Repo tests each model under two agent scaffolds. The best-performing model is able to solve 73.2% of the capabilities in the dataset and resolves only 8.7% of the problems. Our results show that models miss only one or two behaviors of a capability at the hand-offs between components, where in most cases the code for the requirement exists in the submission but is wrong. Agents check the correctness of the generated code using unit tests written from the same reading of the specification as the implementation, so they stop once they pass the unit tests and not when the generated code is correct.
