# Expression Engine

Clear offers an expression to create complex SQL query without using so much of strings object (and thus avoid SQL injection problems !).

## Usage

You can start a query over a model using `YourModel.query`. 
Queries are objects used to build a collection and fetch the models.

Like in SQL, query allow two named `where` and `having`.

Multiple flavors of both methods exists:

```crystal
  # Using named tuple. Use equality operator.
  YourModel.query.where({id: 5}) #SELECT * FROM your_models WHERE id = 5
  # Using wildcard. Good for simple requests without 
  YourModel.query.where("id = ?", 5) #SELECT * FROM your_models WHERE id = 5
  # Using symbol referenced in string.
  YourModel.query.where("id = :id OR other_id = :id", {id: 5}) #SELECT * FROM your_models WHERE id = 5 OR other_id = 5
```

The expression engine allow you to write down your conditions without usage of any strings.

```crystal
  YourModel.query.where{ (id == 5) | (other_id == 5) } #SELECT * FROM your_models WHERE id = 5 OR other_id = 5
```

### Operators

Authorized operators are:

- `&` the AND operator. Note than crystal prevent redefinition of `&&` operator, so Clear use the bitwise `&` operator. Also, due to this limitation, each conditions must be enclosed by parenthesis, `&` having low priority.
- `|` the OR operator. Same than AND operator.
- `==` the equality check. Note than testing equality with `nil` will rewrite the SQL using `IS NULL`. `x == nil` => `x IS NULL`
- `!=` the unequality check. 
- `!` the NOT. `!( x == 1) # => NOT x = 1`
- `=~` the regexp operator. Allow you to use Crystal regular expression directly into Postgres 👍 

### Functions

- `between` helps you check if a value is between a min and a max.

```crystal
MyModel.query.where{ created_at.between(2.day.ago, 1.day.ago) }
```

*Note:* Range and equality (e.g. `created_at == (2.day.ago .. 1.day.ago)` ) should be implemented. PR are welcome 😄 

### Complex access

Expression engine allow you complex access, for example in case of joins:

```crystal
MyModel.joins(...).query.where{ the_joined_models.my_model_id == my_model.id }
```

### Limitation

Setup a variable in the scope of the expression engine can lead to unexpected behavior. Let's say for example:

```crystal
id = 1
MyModel.query.where{ id == 5 } #Will fail !
```

Thankfully, Clear will report an error "The expression engine discovered a runtime-evaluable condition" to avoid you to waste your time. In this case, you should write:

```crystal
id = 1
MyModel.query.where{ raw("id") == 5 } #No more problem !
```

So, any value evaluable at runtime will be evaluated as static value:

```crystal
boolean = false
MyModel.query.where{ published == boolean } #WHERE published = 'f'
```

`raw` offers you a way to bypass anything just putting a raw text as part of an expression.

