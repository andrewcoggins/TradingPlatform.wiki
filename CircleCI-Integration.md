I am using CircleCI for quality assurance (QA) checks on pull requests to TP. Here is how it works: 

1. a developer submits a PR. 
2. circleCI runs all jUnit and system tests in TP. If all of these pass, CircleCI gives the OK to merge the PR. 
If not, the build fails, and circleCI gives a report of the failures. 
3. If there is a CircleCI failure, the developer should track the source of the failure and seek to fix it, and re-commit their PR. Once the build passes the test suite, the developer may merge their PR. 

The purpose of circleCI is to improve the quality of TP by running a full test suite for each PR, making it more consistent and more accessible to other developers