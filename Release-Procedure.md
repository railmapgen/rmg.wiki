1. push something to the master
2. build the project by manually triggering the `build 2` job in the Github actions
3. find the latest version at https://github.com/wongchito/uat-rail-map-generator, or in the action log
4. preview the project by manually triggering the `release` job(version: the latest version in step 3, Environment: UAT)
5. view the uat at https://wongchito.github.io/uat-rail-map-generator
6. release the project by manually triggering the `release` job(version: the latest version in step 3, Environment: PRD)
7. view the released version at https://wongchito.github.io/RailMapGenerator
