# Welcome to the tdjd-kata wiki!

## Kata – Reverse Polish Notation

RPN is a notation used for representing mathematical expressions. It differs from the traditional and widely used infix notation in the order of operators and operands.

*In infix notation the operator is placed between the operands, whereas in RPN, operands are placed first and the operator is located at the end.*

This is an expression written using infix notation:

```
3 + 4
```

The same expression written using RPN:

```
3 4 +
```

### Requirements

We are going to obviate how the expressions are read so that we can focus on solving the problem. Furthermore, we are going to work only with positive integers to simplify the problem, although it shouldn't be very difficult to accept floats or doubles as well. In order to solve this kata, we are asked to fulfill only the following two requirements:

- On invalid input (not a RPN), an error message should be thrown
- It gets an arithmetic expression written using RPN and computes the result

The following code snippet is a small scaffold for us to start our project upon:

```
public class ReversePolishNotation {
  int compute(String expression) {
    return 0;
  }
}

public class NotReversePolishNotationError extends RuntimeException {
  public NotReversePolishNotationError() {
    super("Not a Reverse Polish Notation");
  }
}
````

With the preceding code fragment as the starting point, we are going to proceed, breaking down the requirements into smaller specifications that can be tackled one by one.