A group contains users and operators.\
`Server` and `Channel` are implementing the `Group` class.

Some basic functions exists in groups like `get`, `add`, `remove` and `contains` for users and operators.

A group also have a parent (except the root level) and childs. They are automatically linked and each operations on top level will affect the levels above and below.

| Function     | Action     |
|--------------|------------|
| ~Group       | CASCADE ⬇ |
| getUsers     | STATIC     |
| containsUser | STATIC     |
| addUser      | CASCADE ⬆ |
| removeUser   | CASCADE ⬇ |
| getOperators | STATIC     |
| isOperator   | CASCADE ⬆ |
| promote      | STATIC     |
| demote       | STATIC     |

The instantation of a group can throw a `DuplicatedGroupException` if the parent already have a child with the same identifier.