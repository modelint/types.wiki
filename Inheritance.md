Inheritance defines a new User Type built on top of some other Base or User Type.

For example, a `Shaft ID` User Type can be built on top of an unconstrained Base Type of `String`.

Here `Shaft ID` imposes a constraint via a regular expression such that only values such as "S1", "S2", etc
can be defined. This is a subset of the values defined by the `String` Base Type.

