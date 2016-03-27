GQL Language Spec

## Syntax

### Condition

A **condition** is a string which provides the **property**, **operator** and
**value** in the form **property:operatorvalue**:

- `property` - a path representing the key to filter on
- `:` - separator between property and an operator-value expression
**operator** is optional, so `:` on its own is roughly `=`

### Property

Matches: `[a-zA-Z_][a-zA-Z0-9_.]`

can contain only alpha-numeric characters and _
cannot contain whitespace
must start with a letter
supports . separated paths, E.g. author.name or posts.count
is always lowercase, but accepts and converts uppercase
Filter expressions can be combined using the following:

- `+` - represents **and**
- `,` - represents **or**
- `(` **conditions** `)` - overrides operator precedence by defining a clause

### Operator

- `!` - **not** operator
- `>` - **greater than** operator
- `>=` - **greater than or equals** operator
- `<` - **less than** operator
- `<=` - **less than or equals** operator

### Value

Can be one of the following:

- **null**
- **true**
- **false**
- a **number** (integer or decimal)
- a **literal**
- - Any character string which follows these rules:
- - Cannot contain any of these symbols: `'"+,()><=[]` unless they are escaped
- - Cannot contain whitespace
- a **string** surrounded by single quotes
- - Any character except a single or double quote surrounded by single quotes
- - Single or Double quote **MUST** be escaped
- - Can contain whitespace
- - A string can contain a date any format that can be understood by new Date()

### Special characters

- `:` - filter expression separator
- `+` - **and** symbol
- `,` - **or** symbol
- `(` - left parenthesis **(operator precedence)**
- `)` - right parenthesis **(operator precedence)**
- `-` - **not** operator
- `>` - **greater than** operator
- `>=` - **greater than or equals** operator
- `<` - **less than** operator
- `<=` - **less than or equals** operator
- `[` - left bracket (**in** operator)
- `]` - right bracket (**in** operator)
- `'` - single quote (**string** syntax)
- `"` - double quote - **NOT PERMITTED UNESCAPED**

### Whitespace rules

Whitespace is not permitted inside of a **property**, or inside a **value**
unless the value is surrounded with quotes. Everywhere else, whitespace is
ignored and therefore becomes optional.

This allows for whitespace to be used to improve readability if necessary, as
any of the following are equivalent and will be accepted.

- `featured:true+$having.posts_count:>10, tags:photo,tags:video`
- `featured:true + $having.posts_count:>10, tags:photo, tags:video`
- `featured: true + $having.posts_count: >10, tags: photo, tags: video`
- `featured: true + $having.posts_count :> 10, tags: photo, tags: video`
