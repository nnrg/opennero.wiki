# Neuroevolution: Roomba #

Roomba environment was a decentralized homogeneous neuroevolution-based multi-agent system. It is a multi-agent system because multiple agents need to cooperate to collect pellet on the floor. Every agent is required to make decision in terms of the outcome of its inherent neural network, upgraded by neuro-evolution techniques. It is “decentralized” because no extra central commander to schedule the moving plan of each individual agents and no agent possesses the authority to supervise other agents. It is “homogeneous” because every agent employs the same built-in settings. 

In this assignment, we will be solving a multi-agent coordination problem. That is, given a fixed number of Roomba robots with no prior knowledge of pellets on the floor and chairs that might block the robots, how could these robots collect chips as many as possible? 

# Sensors #
Four built-in sensors are provided for RTNEAT agents, for which you can check out in the module.py. They are with regard to each individual agent:

    * X coordinate of its position
    * Y coordinate of its position
    * X coordinate of the closest pellet
    * Y coordinate of the closest pellet

You will be required to invent a set of sensors that you believe helpful to improving the agents’ performance. 

# Measurements #

The way to evaluate a given set of agents is through the number of pellets collected within a fixed period, say, one thousands episodes of neuro-evolution. You are supposed to monitor the number of pellets collected for agents of different settings, in order to find out the best ones. 

# Code Repository #
The description for the codebase of Roomba Module is as follows: 

  * action_script.py – contains the fundamental movement commands for Roomba agents.
  * agent_handler.py – contains data structure that formulate the state of agent, and initialization of agents. 
  * world_handler.py – contains a series of functions related to generation and placements of pellets.
  * world_configure.txt – contains user-specified information for the positions of pellets. Pellets of type “clusters” means a clustered Gaussian distribution.
  * constants.py -- contains most of parameters that help set up the Roomba environment, i.e. cardinality of the room, size of the Roomba robots, the positions of furniture and chairs and so on. 
  * module.py – contains the Roomba environment setup, designed sensors for agents, and so on. Remember to modify this file if you want to add new type of agent or incorporate new type of sensors. 
  * RTNEATAgent.py – contains the implementation of real-time NEAT agent. 
  * RLAgent.py – contains the tiling tabular reinforcement learning agent. (TODO)
  * client.py – contains UI setting for client-side Roomba module. 

# Greedy Agents #
The default implementation in Roomba Module is an agent that takes greedy decision in each of its step. You can check with adding the default robots and see how it works. Although each individual agent looks efficient in collecting pellets on its own, this approach fails to peak the efficiency since it cannot consider global planning and communication with other agents. For this part, you just need to go over the code repository, to understand the structure of the Roomba environment, and learn how the greedy agents make its moves under such deterministic setting. 

# Neuroevolution
Neuroevolution is a method for modifying neural network weights, topologies, or ensembles in order to learn a specific task. Evolutionary computation is used to search for network parameters that maximize a fitness function that measures performance in the task. Compared to other neural network learning methods, neuroevolution is highly general, allowing learning without explicit targets, with nondifferentiable activation functions, and with recurrent networks. It can also be combined with standard neural network learning to e.g. model biological adaptation. Neuroevolution can also be seen as a policy search method for reinforcement-learning problems, where it is well suited to continuous domains and to domains where the state is only partially observable. 

RTNEATAgent.py provides another implementation that employ RTNEAT technique to evolve the neuros. This implementation only takes two sensors as its input, which might be a limit on its learning power. So your task in this section is to fully understand how the Neuroevolution mechanism works and then to design a set of sensors that would help speed up the learning process of Roomba agents. That is, to make the agents collect more pellets during a fixed period of time. 

# Your Exploration #
We do not expect you to collect all pellets within the room. But you are required to do experiments and respond to the following questions: 
  * What kind of sensors, from the point of view of individual agents, will help to improve the Neuroevolution learning process? How significant it is? 
a.	Suggested sensors 
  * What if one agent knows some status of other agents (e.g. positions, number of pellets have been collected, and so on)? Does this sort of communication between multiple agents improve the learning process? 
a.	Suggested sensors

# Submissions #
Your submission of this project is through canvas. Please turn in 
 * a report that articulates your experiments you have done and explicit response to the above questions.
 * all files that are related to your development of particular agents. 

# References #

For more about neuroevolution mechanism checks out here: 
https://github.com/nnrg/opennero/wiki/NeuroEvolution.

For the paper that characterizes RTNEAT information checks out here: 
http://nn.cs.utexas.edu/?stanley:ieeetec05. 
