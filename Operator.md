A Type defines both a set of assignable values and a set of operators that may be applied to those values.

The Integer type, for example, supports a variety of math and comparison operators.

A User Type like Counter based on Integer, might exclude the math and comparison operators while adding reset, increment, and decrement operators.

We generally think of an operator manipulating whatever the value conforming to a type.

But you can initialize a type with certain operations. Consider the `Nominal` user type.

We can define a User Type based on Nominal like this:

Lane ID

    Nominal(L)

Nominal
    ID :: Integer(1,max)


Here we see that the Nominal 

### Identifiers
1. Name + Type

### Attributes

#### Subject

An operator may be applied to either the value associated with a typed variable or configure the type itself.

**Type:** Type_Value -> Set(type, value)