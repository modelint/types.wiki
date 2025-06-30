A User Type may be initialized with additional data that can be used to format the value assigned to some variable.

A motivating case is the formation of identifier values.

We can define a User Type named `Lane ID` based on Nominal like this:

    Lane ID

      Nominal(prefix: 'L')  // Setting the prefix property at initialization

    Nominal

      ID :: Integer(1, max)


Here we see that the Nominal 

### Identifiers
1. Name + Type

### Attributes

#### Name

**Type:** Property Name -> String("[a-z][a-z]{0,24}")
