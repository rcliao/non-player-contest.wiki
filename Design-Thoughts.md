# Context

This article is intended to store any of the design thoughts toward the contest platform.

## Terminologies

* Platform
* Environment
* Agent

### Platform

Platform is this project itself. It is the application that manages the interactions between the tournament
environment and its agents.

### Environment

Environment in the tournament can be the game or the problem itself. In the long running case, this environment
may be a game like pacman. As to the short running process, it can be as simple as a math problem like a 
fibonacci sequence which expects certain output from the agents below given certain input.

### Agents

Agents are the user submission that will be interacting with the environment. It may be an AI agent that needs
to play the game under certain environment. Or it may be an agent that needs to be able to answer correctly to
the problem.

## Technical Goodies

To me, one of the technical detail that interests me is ability to run each agent (user submission) in an
isolated environment like a Docker container. In theory, we can limit the resource allocated to individual
agent and its environment as well as measuring their usages individually.

However, with this technical decision, there comes with few potential trade offs. In example, it may limit user
submission to be very specific format like requiring user to define not only the source code but also the
Dockerfile so that the contest platform can start off user agent regardless of the runtime dependencies
requirement. This technical limitation, to me, is a big trade off on the design point. Ideally, I want user
to only need to provide what they are writing – their source code – and nothing else.

## Technical Challenges

* Run a Docker container
* Run Docker container in Kubernetes (for massively scaling?)
* Measure container memory/CPU
* Interact with container with stdin and grabbing stdout
* Define main interface between the contest, environment & agents
* Define top level components