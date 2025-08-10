# Command overview

## General commands

### `exit`

Usage:

```
>>>exit
```

Ends program execution.

### `help`

Usage:

```
>>>help
```

Prints a list of available commands

### `sql-update`

Usage:

```
>>>sql-update (sql statement)
```

Executes an update (e. g. UPDATE, DELETE,...) statement on the underlying SQLite database

## Admin commands

### `add-admin`

Usage:

```
>>>add-admin (username) (password)
```

Adds a new admin login to the web interface.

### `remove-admin`

Usage:

```
>>>remove-admin (username)
```

Removes the given admin from the database

## Task Level commands

### `get-level-ratio`

Usage:

```
>>>get-level-ratio (level:i)
```

Prints the ratio in percent belonging to the given level:

| Level | Ratio |
| ----- | ----- |
| 1     | 45.0% |
| 2     | 30.0% |
| 3     | 25.0% |

## Room commands

### `list-rooms`

Usage:

```
>>>list-rooms
```

Prints a list of rooms in the database

### `get-room-level`

Usage:

```
>>>get-room-level (room)
```

Prints the minimum graduation level needed for the given room


### `set-room-level`

Usage:

```
>>>set-room-level (room) (level)
```

Sets the minimum graduation level needed for the given room to `(level)`

### `add-room`

Usage:

```
>>>add-room (room) (level)
```

Adds the given room to the database

### `remove-room`

Usage:

```
>>>remove-room (room)
```

Removes the given room from the database