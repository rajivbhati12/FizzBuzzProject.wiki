Welcome to the FizzBuzzProject wiki!

FuzzBuzzzProject is developed using test-first approach to produce result of
contiguous range of integers with fizz, buzz and fizzbuzz for numbers that are multiples
of 3, 5, 15 and lucky that contains 3 from a given range A report at the end of the output
showing how many times the following were printed:
○ fizz
○ buzz
○ fizzbuzz
○ lucky
○ an integer

Scope: Current implementation of test and application is limited to incrementing integer
Range, however it can be extended for floating point or decrementing range

## Getting Started
These instructions will get you a copy of the project up and running on your local
machine for development and testing purposes.

Prerequisites:
Technology / Language: Java JDK 1.8
Build Tool: Maven
Dependency Artifact:
* junit:junit:jar:4.12
* org.hamcrest:hamcrest-core:jar:1.3
* org.slf4j:slf4j-api:jar:1.7.25
* org.slf4j:slf4j-simple:jar:1.7.25
* org.powermock:powermock-module-junit4:1.6.5
* org.powermock:powermock-api-mockito:1.6.5
* org.apache.maven.plugins:maven-compiler-plugin:3.7.0
* org.apache.maven.plugins:maven-surefire-plugin:2.20.1

## Running the tests:
Intellij/IDE:
* Add New Configuration of Application Type:
* Main class = com.base.FizzBuzzUnitTest or com.base.FizzBuzzIntegrationTest
* Program argument = 1 20
* Use classpath of Module = FizzBuzzProject

Terminal:
* Navigate inside project directory
* `mvn -Dtest=FizzBuzzUnitTest test`
* `mvn -Dtest=FizzBuzzIntegrationTest test`
* `mvn test` - To run both Unit and Integration

Note: A logger is implemented to print input and output only for Integration Test

## Running the Application:
Intellij/IDE:
* Add New Configuration of Application Type:
* Main class = com.base.Main
* Program argument = 1 20
* Use classpath of Module = FizzBuzzProject

Terminal:
* “rajiv-fizzbuzz-1.0-SNAPSHOT.jar” can be generate using `mvn clean package`
* `java -jar "rajiv-fizzbuzz-1.0-SNAPSHOT.jar" 1 20`

## Output:
`1 2 lucky 4 buzz fizz 7 8 fizz buzz 11 fizz lucky 14 fizzbuzz 16 17 fizz 19 buzz`

`fizz: 4 buzz: 3 fizzbuzz: 1 lucky: 2 integer: 10`
