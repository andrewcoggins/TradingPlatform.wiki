## Input Configuration and Parameters

On the server side, TP accepts two kinds of input: command line and JSON. The command line input specification can be found [here](https://github.com/andrewcoggins/TradingPlatform/wiki/Platform-Command-Line-Input-Specification). The JSON file input specification can be found [here](https://github.com/andrewcoggins/TradingPlatform/wiki/Platform-JSON-Input-Specification). 

Input arguments specify the sequence of trading scenarios that the platform is going to run, as well as information on the type and number of items that are going to be traded in these scenarios, how the agents will value these items, and how items and money are endowed to the agents at the beginning of the simulation.

The inputs can be broadly categorized as follows: 

**Outside-simulation arguments:**

These arguments specify details that are external to the simulations. These are `name` and `delayTime`. 

`name` gives a name to the trading platform session. This could be `Second Price Auction` or `Prediction Market Simulation` or whatever the user chooses. 

`delayTime` specifies how long the run should wait for agents to register. A delay time of 15 would give agent-side user 15 seconds to register for the session. A delay time of 1 second, which is not suggested, would give agent-side users only one second to register for the session. 

**NumRuns:**

the argument `numRuns` specifies how many times a Simulation will be run. Specifying a `numRuns` value of 1 will set the Simulation to run only once. Specifying a `numRums` value of 100 or 1000 will set the Simulation to run 100 or 1000 times, respectively. Note that if multiple simulations are specified in the JSON file, they will run in sequence: Simulation A, with a `numRuns` of 100 will run 100 times before simulation B is run at all. 

**Tradeable arguments:**

the arguments within the nested argument `tradeables` specify what the name, type, and number of tradeables that will exist in the simulation. All other references to tradeables in this specification (in valuation and endowments) will reference the tradeables that are created via these arguments. 

`tradeableName` specifies name of a set of tradeables. The names of tradeables are used to keep track of how the tradeables are valued and endowed to agents. The user can specify `tradeableName` to be whatever they choose, so long as it is unique within its respective simulation. Possible `tradeableName` inputs could be "default", "good", "google stock", "lollipop", and so on.

`TradeableType` specifies the type of a set of tradeables. **TODO: more detail on this**

`numTradeables` specifies how many tradeables of a particular name will be created for the simulation.

**Valuation arguments:**

These arguments within the nested argument `valuation` provide details about the distributions of agents' valuations over the simulation's tradeables. 

`tradeableName`: specifies information about the tradeable(s) valued by the particular valuation scheme. In the case of a joint distribution over several tradeable names, multiple tradeable names are specified. Note that every tradeable name specified in `valuation` must correspond to exactly one tradeable name in `tradeable`, and that every tradeable name specified in `tradeable` must have a corresponding entry in `valuation`

`distribution`: gives the Java class name of the distribution from which individual agent valuations are drawn. The full list of options is found in the package `brown.auction.value.distribution.library`. 

`generator`: this nested argument contains the sub-arguments `name` and `parameters`. Together, these specify the number generator used to seed the above distribution. `name` refers to the Java class of the generator. The full list of options is found in the package `brown.auction.value.generator.library`. `parameters` refers to the full list of numerical parameters used as input to the generator of the name `name`. For example, the generator `NormalValGenerator` needs parameters for mean and variance, which are supplied by `parameters`. Generally, the exact number and order of these parameters can be determined by looking at the constructor for the class corresponding to the specified generator name. 

**Endowment arguments:**





