### Overview
The topic of this Master's thesis is about trying to solve the following RQ: **Can SPL techniques be used to improve the creation of Chatbots in an internal confederation context?** For this, we are going to define an SPL of bots, which will be then created with [Xatkit](https://github.com/xatkit-bot-platform) to create a network of bots that query each other through the confidence measure. Following the PICOT framework for RQ, we want to address:

* Does a bot trained with several types of information perform better than several bots trained with only one type of information? Example: Bot A trained with a football book and a tennis book vs Bot B trained with the same football book and Bot C trained with the same tennis book.

* If I have an urgent change in training information that I have used for several bots, how does it affect the botnet? Example: I own a chain of restaurants that have shared products with each other. Each restaurant has a web chatbot for menu consultation. If I make a change to the price of a shared product, how can I propagate the change to all bots automatically?

### Problem
Hierarchization of bots and modularization of bot systems. If I need to update a piece of information shared by several bots, I have to go one by one making the change.

### Why is this a problem?
If I have 20 chatbots for my store and I change the price of something, how does it all cascade? If I have matching data in my bot for two different fields, for example, a tennis player and a cook with the same name, can I cause context problems for the bot?

### Solution 
Confederative network of bots, individual, isolated, very expert in specific topics. A bot gateway that redirects according to the user's need to the most knowledgeable bot.

### Why is it a good solution?
By having the information isolated, it is easier to train and if we need to add a new module we don't have to affect all the bots.

### Scope of the project

In this project we want to develop a framework for the automated construction of bots communicating with each other. The idea is to maximise the isolation and expertise in a very specific topic of each bot, creating modules of concrete and specific information. Furthermore, these modular bots should be extendable by creating a parent-child hierarchy, where if I create a bot B from a bot A and update information in A, B should reflect these changes. For the proof of concept, we will follow the following roadmap:
	
1. Creation of several bots with expertise in different topics.
2. Connecting bots through a gateway.
3. Redirect the user queries to the best bot.
4. Duplication of bots via hierarchy.
5. Updating hierarchies.