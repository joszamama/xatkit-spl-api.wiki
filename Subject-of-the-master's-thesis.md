###  The topic of this Master's thesis is about trying to solve the following RQ: **Can SPL techniques be used to improve the creation of Chatbots in an internal confederation context?**

For this, we have addressed 4 main aspects:

### Problem: 

Hierarchization of bots and modularization of bot systems. If I need to update a piece of information shared by several bots, I have to go one by one making the change.

### Why is this a problem: 

If I have 20 chatbots for my store and I change the price of something, how does it all cascade? If I have matching data in my bot for two different fields, for example, a tennis player and a cook with the same name, can I cause context problems for the bot?

### Solution: 

Confederative network of bots, individual, isolated, very expert in specific topics. A bot gateway that redirects according to the user's need to the most knowledgeable bot.

### Why is it a good solution: 

By having the information isolated, it is easier to train and if we need to add a new module we don't have to affect all the bots.

### TL;DR: 

We are going to define an SPL of bots, which I am creating with xatkit to create a network of bots that query each other through the confidence measure.