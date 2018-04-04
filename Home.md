ANTLRnlp is an undergraduate capstone project. Phase one is programming an application that can parse English sentences into syntax trees with ANTLR, a tool meant for formal languages. Phase two is to create a readability score, in line with something like the [Flesch-Kincaid Readability Tests](https://en.wikipedia.org/wiki/Flesch%E2%80%93Kincaid_readability_tests), that takes sentence structure into account in a way that no other readability test has so far.

Blog can be found [here](https://antlrnlp.wordpress.com/).

## Download the .jar
To jump right in to using ANTLRnlp, [download the jar](https://github.com/emilycoleman/ANTLRnlp/releases).

## Build instructions
To play around with my source code or test out the most recent version of ANTLRnlp, download and build my project with these instructions.

### On mac/linux

git clone https://github.com/emilycoleman/ANTLRnlp.git

cd ANTLRnlp

./gradlew build

./gradlew run


### # On windows

git clone https://github.com/emilycoleman/ANTLRnlp.git

dir ANTLRnlp

gradle build

gradle run