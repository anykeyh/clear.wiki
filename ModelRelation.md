Clear offers to map `belongs_to`, `has_one`, `has_many`, `has_many through:` relations.

## Belongs to

belongs to relation is setup on the side where the foreign key is. For example, if a post belongs to a user, that's mean the post has a column connecting to the user (ex: `author_id`).

### Example

```crystal

class Post
  include Clear::Model

  belongs_to user : User, foreign_key: "author_id"
end
```

You can then call the user through post:

```
p = Post.query.first
p.user #Will fetch the user
```

By convention, the default value for `foreign_key` is `[model_name.underscore]_id`, for example `user_info_id` for the class UserInfo.

Optionally, you can force to use other names:

| param | |
|---|---|
| foreign_key | Name of the foreign key |
| primary | If the foreign_key is also the primary key of this table |
| key_type | The type used for the key. Default is Int64? |

By choice, `belongs_to` relation are always nilable. To use the object not nil, use `name!` instead of `name`:

```crystal
post.user! #< not nil !
```

## Avoiding N+1 queries
The problem with the calling of a relation is it will trigger a query for each call. For example:

```crystal
 Post.query.map do |p|
    p.user!.name
 end
```

This will call a request for fetching the post, then a request for each call to user.
To avoid this, you can encache the relation:

```crystal
  Post.query.with_user.map do |p|
    p.user!.name
  end
```

Here, only two requests will be executed.