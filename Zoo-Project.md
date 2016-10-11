## Base Requirements

Prototype a Zoo Management System in a Swift Playground that provides the ability to track the people and animals in a zoo

- Create a `Person` Class
- Create an `Animal` Class
- Think about how you would design each class to be initialized from a user input

## Bronze Challenge

- Transition the base you created in a Playground to a command line project that can gather user input
- Accept user input from the command line and create an instance  of `Animal` and `Person` based upon it
- Display the information for each to the user

## Silver Challenge 

- Create a `Zoo` class that can store multiple instances of `Person` and `Animal`
- Allow the CLI to accept basic commands to list all instances of `Animal/Person` and add instances of `Animal/Person` to the Zoo
- Make sure the program has flow control and continues to run until the user wants to exit

## Gold Challenge

- Add `Employee` and `Visitor` classes that inherit from the `Person` Class
- Add classes that represent at least 3 different animal species that inherit from the `Animal` class
- Allow the user to define which subclass of `Person` and `Animal` they would like to initialize
- Create an Enum that allows you to define the exhibit an `Animal` is in