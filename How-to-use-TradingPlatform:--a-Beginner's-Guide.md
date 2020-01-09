## Introduction 

TradingPlatform is easy to use. This page outlines the basics needed to use TradingPlatform- it describes i. how to run a Simulation in the Trading Platform using an IDE (like eclipse) or using a Java file that runs the server and agents as separate threads, ii. how to specify input for a simulation, and iii. how to write functioning agent-side code. 

## How to run TP Simulations

### Running TP in an IDE
A complete simulation of the platform occurs when agents connect to and interact with the server where the simulation is hosted. In order for this to occur, the server has to be started, and then the agents must connect to the server- the server and the agent are independent entities that communicate using sockets. After the server has been started, there is a short period during which agents can register with the server. 

**Starting the Server**

**To start the server, simply run Main.java, within the directory 'brown.user.main.library', with one argument specifying path to the JSON file containing the scenario's inputs**. By convention, all these JSON files will be stored in the folder /input_configs within the top-level directory. In an IDE, this argument can be specified in the project's run configurations. Given an input file called 'basic_input.json', in Eclipse one could specify the argument as follows: 

![](https://github.com/andrewcoggins/TradingPlatform/blob/master/images/Screen%20Shot%202019-08-08%20at%204.37.25%20PM.png)


Once TP's server is started, it will sleep for a specified amount of time and allow agents to register. During this time, users must start their agents to register them to the platform. **To start an agent, simply run the agent file (i.e. BasicAgent.java)**. All agents are stored in the directory brown.user.agent.library. If an agent successfully connects, the agent and server consoles will both indicate that the agent has registered to the server. The server will assign the agent with a unique ID. 

![](https://github.com/andrewcoggins/TradingPlatform/blob/master/images/Screen%20Shot%202019-08-08%20at%204.45.55%20PM.png)

After the agents are registered and the server's registration period is over, the simulation will run to completion.

### Running TP in a .java file using Threads

Running the Platform using Threads takes advantage of the fact that the server and each individual agent run in a separate Java thread. While running the Platform directly from an IDE may be more convenient for beginners and for teaching exercises/competitions, running the Platform from another file may be more convenient for controlled settings. 

Doing so is equally simple- a user just needs to define a class that runs a server thread and any number of agent threads, and run these threads together. An example of such a class can be found [here](https://github.com/andrewcoggins/TradingPlatform/blob/master/src/simulations/java/brown/simulations/BasicSimulation.java). By convention, all such simulations should be stored in src/simulations/java. 

## Specifying Trading Platform input

platform input is specified in an input JSON [like this one](https://github.com/andrewcoggins/TradingPlatform/blob/master/input_configs/basic_auction.json). An input guide can be found [here](https://github.com/andrewcoggins/TradingPlatform/wiki/Input-configuration-and-parsing) and the input specification can be found [here](https://github.com/andrewcoggins/TradingPlatform/wiki/Platform-JSON-Input-Specification). 

The input configuration specifies the simulation the platform will run. Many of the input parameters are pointers to classes within the platform code. Endowment distributions are imported from [this folder](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/main/java/brown/auction/endowment/distribution/library). Value distributions are imported from [this folder](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/main/java/brown/auction/value/distribution). Random number generators used for Valuations and Endowments are found in [this folder](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/main/java/brown/auction/value/generator/library). Rules are found [here](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/main/java/brown/auction/rules). 

Endowment and Valuation Distributions take generators as parameters. These generators take numerical values as input parameters. Endowment and Valuation Distributions produce Endowments and Valuations, which are given to agents at the beginning of a Simulation. 

Rules take no external parameters. They do not return anything, but instead update the internal states of their Markets. 

Platform users should feel free to write their own Endowment and Valuation Distributions, Generators, and Rules, and store them in the appropriate directories. Platform users are also encouraged to write input config JSONs that specify simulations, and to write simulation runs in [this folder](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/simulations/java/brown/simulations). 

## Writing agent code

Trading Platform Agents run in separate threads than the rest of the platform. They communicate with the platform simulation through an event listener that responds to and sends messages via TCP. Every Platform run must have a Simulation, and a set of agents to participate in the Simulation. 

Agents receive and send messages with the thread that is running the simulation ('Server'). These messages are found [here](https://github.com/andrewcoggins/TradingPlatform/tree/master/src/main/java/brown/communication/messages/library). 

Agents receive messages requesting trades with the server- this prompts an agent method that will send a TradeMessage to the server in response. This is where the user can implement a bidding strategy. 

At different points in an auction, an agent will also receive messages providing information about the market and the agent's winnings. These messages do not warrant a response, but can inform agent bidding strategies. 

A very simple agent can be found [here](https://github.com/andrewcoggins/TradingPlatform/blob/master/src/main/java/brown/user/agent/library/SimpleAgent.java). 


