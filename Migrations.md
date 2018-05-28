# Migration

Clear offers a migration system. Migration allow you to handle state update of your database.

Migration is a list of change going through a direction, up (commit changes) or down (rollback changes).

In clear, a migration is defined like this:

```crystal
class MyMigration1
  include Clear::Migration
  
  def change(direction)
    direction.up do 
      #do something on commit
    end

    direction.down do 
      #do something on rollback
    end
  end
end
```
# Executing custom SQL

The basic usage is to execute your own SQL (e.g. CREATE TABLE, ALTER, GRANT etc...).

To do it, just call `execute` into your direction block.

## Example

```
class MyMigration1
  include Clear::Migration
  
  def change(direction)
    direction.up do
      execute("CREATE TABLE my_models...")
    end

    direction.down do 
      execute("DROP TABLE my_models")
    end
  end
end
```

# Built-in helpers

Clear offers helpers for simplify declaring your migration

## Creating a table

## Adding & Removing columns

## Adding indexes


# Migration ordering

Migration should be ordered by a number. This number can be written in different way:

- In case of mixing multiple classes into the same file, you can append the number at the end of the class name:

```crystal
class Migration1
  include Clear::Migration

  def change(dir)
    #...
  end
end
```

If you're using one file per migration, you can prepend the ordering number at the start of the file name:

```
1234_migration.cr
```

Finally, if you feel more rock'n'roll and build a complex dynamic migration system on top of Clear, you can override the uid method:

```crystal
class Migration1
  include Clear::Migration

  def uid
    123_i64 #Number must be a signed 64bits integer !
  end

  def change(dir)
    #...
  end
end
```
