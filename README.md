
# Problem Context 

This is a Go code review exercise. 

The Nomad scheduler tracks different tasks running on client nodes. They are called "allocations". We want to add an API for showing the top K most resource intensive allocations on each client node, where resources are CPU, disk and memory. 

The code in this PR is for the backend for such an API. It creates a tracker to update allocations by their resource utilization, and methods to return top K by each resource. 

# Candidate Expectations

- Candidates are expected to review the code and make comments in the pull request. 

- Candidates are expected to suggest design improvements, idiomatic syntax improvements, test improvements, as well as   identifying defects or bugs in the code. 
