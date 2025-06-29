A User Type can have an arbitrarily complex internal structure.

For example, The `Line Segment` User Type consists of two internal components:

    Line Segment

      Point A :: Point
      Point B :: Point

Each of these two Components has a name and an associated Type defining what values can be assigned.

We could also define the Point User Type with two more components



  In this current version of the 
Types domain, we'll settle for a basic hierarchical decomposition. Thus a User Type can specify multiple internal

For now, we define a User Type in terms of one or more Components, each of which is a placeholder for a value of some Type.

### Identifiers
1. Name + Container

### Attributes

No non-referential attributes.

#### Name

**Type:** X, based on String

