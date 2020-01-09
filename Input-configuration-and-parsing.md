## Input Configuration and Parameters

On the server side, TP accepts JSON input. The JSON file input specification can be found [here](https://github.com/andrewcoggins/TradingPlatform/wiki/Platform-JSON-Input-Specification). 

Input arguments specify the sequence of trading scenarios that the platform is going to run, as well as information on the type and number of items that are going to be traded in these scenarios, how the agents will value these items, and how items and money are endowed to the agents at the beginning of the simulation.

The inputs can be broadly categorized as follows: 

**Outside-simulation arguments:**

These arguments specify details that are external to the simulations. These are `name` and `delayTime`. 

`name` gives a name to the trading platform session. This could be `Second Price Auction` or `Prediction Market Simulation` or whatever the user chooses. 

`delayTime` specifies how long the run should wait for agents to register. A delay time of 15 would give agent-side user 15 seconds to register for the session. A delay time of 1 second, which is not suggested, would give agent-side users only one second to register for the session. 

**NumRuns:**

the argument `numRuns` specifies how many times a Simulation will be run. Specifying a `numRuns` value of 1 will set the Simulation to run only once. Specifying a `numRums` value of 100 or 1000 will set the Simulation to run 100 or 1000 times, respectively. Note that if multiple simulations are specified in the JSON file, they will run in sequence: Simulation A, with a `numRuns` of 100 will run 100 times before simulation B is run at all. 

**Item arguments:**

the arguments within the nested argument `items` specify what the name, type, and number of items that will exist in the simulation. All other references to items in this specification (in valuation and endowments) will reference the items that are created via these arguments. 

`itemName` specifies name of a set of items. The names of items are used to keep track of how the items are valued and endowed to agents. The user can specify `itemName` to be whatever they choose, so long as it is unique within its respective simulation. Possible `itemName` inputs could be "default", "good", "google stock", "lollipop", and so on.

`numItems` specifies how many items of a particular name will be created for the simulation.

**Valuation arguments:**

These arguments within the nested argument `valuation` provide details about the distributions of agents' valuations over the simulation's items. 

`itemName`: specifies information about the item(s) valued by the particular valuation scheme. In the case of a joint distribution over several item names, multiple item names are specified. Note that every name specified in `valuation` must correspond to exactly one item name in `item`, and that every name specified in `item` must have a corresponding entry in `valuation`

`distribution`: gives the Java class name of the distribution from which individual agent valuations are drawn. The full list of options is found in the package `brown.auction.value.distribution.library`. 

`generator`: this nested argument contains the sub-arguments `name` and `parameters`. Together, these specify the number generator used to seed the above distribution. `name` refers to the Java class of the generator. The full list of options is found in the package `brown.auction.value.generator.library`. `parameters` refers to the full list of numerical parameters used as input to the generator of the name `name`. For example, the generator `NormalValGenerator` needs parameters for mean and variance, which are supplied by `parameters`. Generally, the exact number and order of these parameters can be determined by looking at the constructor for the class corresponding to the specified generator name. 

**Endowment arguments:**

Endowments for agents consist of items and money. So input endowment arguments allow for the possibility of endowing agents with items and money at the beginning of the simulation. 
'item' is the outer argument for specifying items. Within it is 'itemName', which specifies the name of the item to be endowed, 'numItems', which specifies the number of items of that name to be endowed. 'Money' simply specifies how much money the agents should be endowed with at the beginning of the simulation. 

It is feasible that all agents may not share the same initial endowment. The 'frequency' argument determines how frequently an endowment is given to agents, compared to other endowments. For instance, if three endowments are specified each with a frequency of 1, 2, and 1, the first and last will be assigned to agents with a frequency of 25%, while the second will be assigned to 50% of agents. This allows for some flexibility in providing unequal endowments. 

**Market Arguments:**

These arguments specify the sequence of markets that the simulation will run. The platform is able to run separate markets simultaneously, so this set of arguments specified a sequence of market blocks that are run simultaneously.

'Seqmarket' defines the sequence of market blocks. 'SimMarket' defines each market block in the sequence. The Platform will run blocks of markets specified first in the list first. Note that a user does not have to enter more than one market in a SimMarket market block- if each SimMarket is defined to include only one market, the platform will run these markets in sequence. Alternatively, If the user specifies only one market block in SeqMarket, all the markets in this block will run simultaneously and then the simulation will end or reset. 

Each individual market is opened with a set of rules and items. 
'aRule' specifies the market's allocation rule. 
'pRule' specifies the market's payment rule.
'qRule' specifies the market's query rule.
'actRule' specifies the market's activity rule.
'irPolicy' specifies the market's information revelation policy. 
'tCondition' specifies the market's termination condition. 

'items' specifies what items the market will run with. if a particular 'itemName' is specified, the market will be traded on all the items with that name. 

## Parameter parsing

All parameters are initially received in a Main class, that either accepts command line arguments or a json. Depending on the input type, the arguments are parsed by a CommandLineParser class or a JsonParser class, and input into a series of configs for the argument types: ValuationConfig, ItemConfig, EndowmentConfig and MarketConfig all house their respective input arguments. SimulationConfig collects all these seperate configs as well as the other simulation arguments. The SimulationConfig is parsed by another class, ConfigRun, that sets up the simulation's Managers and runs the simulation. From here, the platform runs autonomously.  
