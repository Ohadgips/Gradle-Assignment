# Gradle Assignment
## To Set Up Gradle And The Repository
### 1. Clone Gradle-Assignment  
  1.1 set up your git config name: `git config --global user.name "your name"`  
  1.2 set up your git config email: `git config --global user.email "your email"`  
  1.3 clone the repo: `git clone https://github.com/Ohadgips/Gradle-Assignment.git`  
  1.4 it will ask you name and password/token for github 
### 2. Install Gradle
  2.1 install SDKMAN: `curl -s "https://get.sdkman.io" | bash`  
  2.2 run sdkman setting file: `source "$HOME/.sdkman/bin/sdkman-init.sh"`  
  2.3 install gradle: `sdk install gradle 8.12`
### 3. Give Execute Permission $ Clean Old Builds
  3.1 run: `chmod +x gradlew`  
  3.2 clean old build: `./gradlew clean build`
### 4. Optional Running
 - To run all test together run: `./gradlew clean test`
 - To run all test with scan together run: `./gradlew clean test --scan`
## Yuval - I Choose:
1. reverse given string
2. add two integers
3. filter even numbers from a list of integers

## Ohad Gips - I Choose:
### 1. Check if a string is a palindrome 
#### (testIsPalindrome)
  1.1 Run test for isPalindrome function: `./gradlew test --tests "AppTest.testIsPalindrome"`  
  (it tests all inputs to isPalindrome like: empty string, with mixed cases, with special cases and numbers...)  
  1.2 To run test with scan: `./gradlew test --scan --tests "AppTest.testIsPalindrome"`  
### 2. Check if number is prime  
#### (testIsPrime)
  2.1 Tun test for isPrime function: `./gradlew test --tests "AppTest.testIsPrime"`    
  (it tests all inputs to isPrime like: small int prime,large int prime, not a prime...)  
  
  2.2 To run test with scan: `./gradlew test --scan --tests "AppTest.testIsPrime"`
### 3. Calculates the average of an array of integers  
#### (testAverageNormal, testAverageWithNegatives, testAverageEmptyArray)
  3.1 Run test for average function: `./gradlew test --tests "AppTest.testAverageNormal"`      
  (it tests all normal test for averge:positive numbers and expected result, wrong expected result, single num array)    
  
  3.2 To run test with scan: `./gradlew test --scan --tests "AppTest.testAverageWithNegatives"`  
  (it test all test with negtaive number for averge function: expected negative averge, expected zero)  
  
  3.3 Run test for isPalindrome function: `./gradlew test --tests "AppTest.testAverageEmptyArray"`  
  (it test if given empty array for averge function)  

  3.4 Can run all this test with scan when you add `--scan` before '--tests'

