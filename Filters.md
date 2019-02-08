`Filter`s are implemented in EncompassRest in much the same way as `QueryCriterion`s are in the Encompass SDK. You can combine them to form logical combinations using the `Or` and `And` methods. One difference however is that they're immutable so you must create new filters if you need to change the filter criteria. Below are a list of things to keep in mind when combining filters.

### Logical operations can be joined end-to-end
* `A.And(B).And(C).And...`
### Operation sequence is important when combining ANDs and ORs
* Sequential function calls produce left-associative groupings
* Always be explicit to ensure proper logic!
### Examples:
* `A.And(B).And(C) => A And B And C`
* `A.And(B).Or(C) => (A And B) Or C`
* `A.And(B.Or(C)) => A And (B Or C)`
* `A.And(B).Or(C).And(D) => ((A And B) Or C) And D`
* `A.And(B).Or(C.And(D)) => (A And B) Or (C And D)`