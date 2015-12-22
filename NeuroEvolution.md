## Introduction ##

![neuroevolution.png](neuroevolution.png)

[Neuroevolution](http://nn.cs.utexas.edu/?miikkulainen:encyclopedia10-ne) is a method for modifying neural network weights, topologies, or ensembles in order to learn a specific task. Evolutionary computation is used to search for network parameters that maximize a fitness function that measures performance in the task. Compared to other neural network learning methods, neuroevolution is highly general, allowing learning without explicit targets, with nondifferentiable activation functions, and with recurrent networks. It can also be combined with standard neural network learning to e.g. model biological adaptation. Neuroevolution can also be seen as a policy search method for reinforcement-learning problems, where it is well suited to continuous domains and to domains where the state is only partially observable.

In OpenNERO, neuroevolution is primarily demonstrated in the [NERO Game environment](NeroMod). The particular neuroevolution method is [rtNEAT](http://nn.cs.utexas.edu/?stanley:ieeetec05), i.e. an evolutionary algorithm that adapts the weights and the topologies of neural network controllers. With a little bit of work (left as an exercise), rtNEAT can be used to solve (instead of Q-learning) the [Maze Running task](MazeMod) as well as the [Roomba](RoombaMod) task, and perhaps even the [Towers of Hanoi](BlocksWorldMod) task.

## Running the Demo ##

To run the demo, first:

  1. Start OpenNERO
  2. Start the Neuroevolution experiment
  3. Select Agents you want to experiment with from the toggle button
  4. Modify the number of agents you want to experiment with
  5. Click on the "Add Robots" button to start the demo
  6. Click "Pause" and then "Exit" when you want to stop the evolution

There are two type of built-in robots in Roomba: one is the scripted "greedy" agents and the other is the AI "RTNeat" agents. You should try both of them before designing yours. 
For the scripted greedy robots, every agent goes towards its nearest crumbs at each steps and thus it might get blocked by the furniture. The RTNeat agents use neuros with augmented topology as their internal representation of external environment and make decisions based on sophisticated inferences. With AI RTNeat robots, you are expected to see the horrible performance initially and then remarkable learning progress of those agents. However, even with long-lasting learning, agents with limited amount of environmental information (sensors) still cannot collect all pellets. 

## Fitness in Roomba ##
The way to evaluate the fitness of evolving agents is to examine how many pellets are collected at a given time. 
There are also built-in tools to monitor the fitness of currently evolving agents. 

Every time you finish running a particular type of agents and click "exit" at the control panel of Roomba Module, the data (number of collected pellets v.s. episodes counts) will be recorded to Collected.[time].csv file. [time] is the system time when you click the "exit" button. The first column of the csv file is the episode count, and the second column is the number of pellets collected by all joined agents. One examplar csv file is as follows: 

    1, 9
    2, 50
    3, 35
    4, 40
    5, 121
    6, 187
    7, 224

plot_crumbs.py is a utility script (under the root repository of OpenNero) that takes the above csv file as its only argument and plots the number of collected crumbs with regards to the counts of episodes. The way to call this scripts is as follows:

    python plot_crumbs.py [csv_file]

One example of the plot is as follows: 


![neuroevolution_collected_plot.png](neuroevolution_collected_plot.png)
    
