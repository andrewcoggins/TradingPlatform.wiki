
**1/01 - 1/20:**
refactored input spec, built parser, configs and managers to handle input. tested configs, and parser. Parser test has since broken. 

**1/21 - 1/28:**
moved Whiteboard into MarketManager. made delayTime a parameter of run() in ConfigRun. Created MessageServer Interface and class. Removed defunct packages; moved message.library package from platform folder to mechanism folder. Changed input specification to allow for joint distribution over types of tradeables. moved parsers and configs into brown.user.main. 

**goals for 1/28-2/2:**
 refactor user.main package to accommodate change to input specification. move numRuns and delayTime into SimulationConfig. re-test simluation config. fix command line parser test. build working valuation distribution and test. build a working value generator and test. build working IValuation and test. delete totally defunct unit tests. Test 'easy' managers. create drafts of 'hard' managers (account manager, market manager). If possible, test account manager and start testing parts of market manager. 



**1/28-2/2:**
-refactored valuation distribution: map<String, List<ITradeable>>
-created valuation config refactored tradeable config and simulation config.
-refactored tests, wrote test for valuation config. 
-rafactored valuation manager. 
-added num individual runs for simulation
-fixed command line parser test
-fixed issues with generator constructor in config run and command line parser, related to new valuation config
-created AbsValuation generator, rewrote normal generator, tested, deleted some other older valuations. 
-tested AdditiveValuation
-test additive valution distribution. 
-rearranged main folder. moved managers into manager folder.
-wrote tradeable manager test.  
-wrote domain manager test. 
-wrote world manager test. 
-wrote valuation manager test valuation creation. 
-wrote valuation manager test agent valuation getting/setting.
-simplified Account class
-started Account test

**goals for 2/2**
-change 'mechanism' to 'communication'
-move tradeables out of mechanism
-move 'server' into 'communication'? 
-orderbook- list of uncompleted transactions
-finish last week's roll-over items. 
-documentation for progress thus far. 

**2/2 - 2/9:**
-mechanism -> communication
-mechanism.tradeable -> platform
-platform.server -> communication.messageserver
-deleted defunct tests, pieces of code that don't compile: lots of agents
-circleCI integration: automatic qa checks for commits. 
-documented CircleCI integration
-account test
-initial endowment test
-account manager test
-documented command line input specification

**2/9 - 2/23:**
-Interfaces and abstract classes for Trade TradeRequest, Registration messages
-Drafted market manager interface
-interfaces for IInformationMessage and IInformationRequestMessage
-GameBidTest
-OneSidedBidBundleTest
-updated SimulteneousMarket
-SimulataneousMarketTest
-updated FlexibleRules
-FlexibleRulesTest

**2/24 - 3/2:**
-removed option to specify number of tradeables per tradeable type for market. 
-designed new architecture for MarketManager, SimulationManager, Whiteboard. 
-Completed input parameters and parsing documentation. (need to fix some formatting)

**3/3 - 3/8:**
-updated message structure- added and deleted messages
-simplified IMessageServer class
-removed IChannel classes
-updated ISimulationManager class
-updated IMarketManager class
-updated methods in IAccountManager
-updates methods in IValuationManager
-filling in market manager, adding synchronization
-beginning of updates to market interface, create market public state
-abstract IErrorMessage to IStatusMessage
-add resets to managers

**3/9-3/15**
-drew up item-cart structure

**3/16-3/31**
-implemented item-cart structure, and the changes it has on valuation and bid bundles. 
-added 'name' field to Tradeable
-updated failing tests to pass. 
-added detail to whiteboard, MarketManager, SimulationManager

**4/01-4/07**
-updated valuation packages with an expanded structure. 
-wrote basic query and activity rules
-updated market, marketstate and whiteboards to make everything fit together smoothly
-removed ITradeable from items

**4/14-4/21**
-Wrote working JSON parser class

**4/21-5/05**
-Dynamic loading with reflection for kryo startup
-test Carts, items, 
-fix tests for base Client, Server
-Create Simple highest price allocation, test
-Create one shot termination and test
-Resurrected Trading Platform Trello board

**5/05 onward: refer to Trello board**
