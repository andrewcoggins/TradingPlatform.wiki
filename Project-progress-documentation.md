## Trading Platform progress documentation

### 1/01 - 1/20: ### refactored input spec, built parser, configs and managers to handle input. tested configs, and parser. Parser test has since broken. 

### 1/21 - 1/28: moved Whiteboard into MarketManager. made delayTime a parameter of run() in ConfigRun. Created MessageServer Interface and class. Removed defunct packages; moved message.library package from platform folder to mechanism folder. Changed input specification to allow for joint distribution over types of tradeables. moved parsers and configs into brown.user.main. 

### goals for 1/28: refactor user.main package to accommodate change to input specification. move numRuns and delayTime into SimulationConfig. re-test simluation config. fix command line parser test. build working valuation distribution and test. build a working value generator and test. build working IValuation and test. delete totally defunct unit tests. Test 'easy' managers. create drafts of 'hard' managers (account manager, market manager). If possible, test account manager and start testing parts of market manager. 
