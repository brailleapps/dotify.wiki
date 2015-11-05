# Building and Running #

## Building the Project ##
The distribution is built by running 

``gradlew build`` 

To build only one sub project, run with ``-p [module]``

The gradle build can also generate Javadoc and run unit tests. 

Files created as a result of running gradle are placed in the ``build`` directory of each sub project and should not be added to the repository.

Note: Some files related to the build process are still placed in the "ant-build" folder.

## IDE ##
Files for Eclipse Mars exist in the repository.

## Testing ##
Unit tests can performed by running 

``gradlew check``

## Committing code ##
If applicable, add unit tests to verify your changes and make sure that all unit tests pass before committing code to the project. Also, remember to enter a descriptive commit comment, describing the key aspects of your work.