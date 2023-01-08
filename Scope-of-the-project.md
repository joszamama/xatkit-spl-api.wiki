### Scope of the project

In this project we want to develop a framework for the automated construction of bots communicating with each other. The idea is to maximise the isolation and expertise in a very specific topic of each bot, creating modules of concrete and specific information. Furthermore, these modular bots should be extendable by creating a parent-child hierarchy, where if I create a bot B from a bot A and update information in A, B should reflect these changes. For the proof of concept, we will follow the following roadmap:
	
1. Creation of several bots with expertise in different topics.
2. Connecting bots through a gateway.
3. Redirect the user queries to the best bot.
4. Duplication of bots via hierarchy.
5. Updating hierarchies.