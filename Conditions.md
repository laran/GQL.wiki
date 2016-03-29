Conditions are made up of a [Property](Properties), a [Comparison Operator](Comparison-Operators) and
a [Value](GQL-Syntax#value). They're analogous to the elements of a SQL WHERE clause.

For example:

property | operator | value
-------- | -------- | -----
name     | =        | 'John'
price    | <        | 5.00
created_at| >       | '2016-03-01'

GQL converts a set of Conditions into a set of where clauses that GQL then
then applies to a Knex query builder in order to define an actual query.

Read about [Operators](Operators) to see what types of Conditions are supported.
Read about [Clauses](Clauses) to see how to assemble Conditions for more complex
logic.
