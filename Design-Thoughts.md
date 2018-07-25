# Context

This article is intended to store any of the design thoughts toward the contest platform.

## Technical Goodies

It will be interesting to run all submissions in a container and measure the container accordingly (in its CPU and its memory). However, this would require the submission to be in very specific format (e.g. they need to probably provide the Dockerfile, main code and what not). This may not end up being a good design choice because it limits the user input by the technical decision. In other word, it's better off staying away from requiring user to input more than what they need to provide (the source code itself).

## Technical Challenges

* Run a Docker container
* Run Docker container in Kubernetes (for massively scaling?)
* Measure container memory/CPU
* Interact with container with stdin and grabbing stdout
* Define main interface between the contest, environment & agents
* Define top level components