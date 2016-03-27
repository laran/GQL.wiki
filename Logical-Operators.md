There are two logical operators: `and` and `or`.

GQL | JSON | SQL
--- | ---- | ---
`+` | &lt;implied&gt; | AND
`,` | `$or` | OR

In the string API boolean operators are stated explicitly. In the JSON API
conditions default to AND. OR conditions are stated explicitly with $or.

### Examples

GQL | JSON | SQL
--- | ---- | ---
`title:Foo+summary:Bar` | `[{title:'Foo'}, {summary: 'Bar'}]` | `title = 'Foo' AND summary = 'Bar'`
`title:Foo,summary:Bar` | `[{title:'Foo'}, {$or: {summary: 'Bar'}}]` | `title = 'Foo' OR summary = 'Bar'`

Boolean conditions can be [Negated](Negation) and grouped together into [Clauses](Clauses).
