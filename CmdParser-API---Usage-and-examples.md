# CmdParser class
The CmdParser library is designed to facilitate easy implementation of a robust command-line argument interface inspired by [pythons' argparse library](https://docs.python.org/3/library/argparse.html). This document is meant to be a reference on how to use the library.
## How to use
~Simple addition example:
```java
public class Add{
    public static void main(String[] args) {
        var argParser = new CmdParser(new Argument[]{
                new MandatoryIntArgument("value1", "First value.", 'a'),
                new MandatoryIntArgument("value2", "Second value.", 'b')
        }, "Program description", "Add.jar", "Help footer");
        try {
            argParser.parseArguments(args);
            if (argParser.isPresent("help")) {
                System.out.println(argParser.getHelp());
                System.exit(1);
            } else {
                int value1 = (int) argParser.getValue("value1");
                int value2 = (int) argParser.getValue("value2");
                System.out.printf("%d + %d = %d\n", value1, value2, value1 + value2);
                System.exit(0);
            }
        } catch (Exception e) {
            System.out.println("Error with input: " + e.getMessage());
            System.out.println(argParser.getHelp());
            System.exit(-1);
        }
    }
}
```
```shell
output of above example
```
~explanation of where which exception can occur
### Examples

## Argument types
~explanation of FlagArgument vs Default vs Mandatory
### Shared constructor parameters
### FlagArgument
### String arguments
### Integer arguments
### File arguments
