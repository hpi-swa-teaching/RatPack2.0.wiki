# Setting up an Application

An application needs to be a subclass of `RPApplication`.

To start an app in workspace:
```
app := RPExampleApplication new.
app name: 'Example name'.
app portNumber: 4567.
app start.
```

To stop an app in workspace:
```
app stop.
```

When using `RPControlPanel` (start via `RPControlPanel new openInWorld`):
- `Ctrl-a` to add a new application (has to be a subclass of `RPApplication`) 
- `Ctrl-x` to remove an application
- `Ctrl-r` to remove all applications
- right-click on an application to see all available actions

# Setting up a Model

1. Create a data class with instance variables e.g.
 ```smalltalk
Object subclass #RPExampleDataClass
instanceVariableNames: 'title content'
```
2. Create model class (subclass of `RPModel`). It needs the following class methods:
* `dataTypes` - returns dictionary with data types for instance variables of the data class (this are the attributes of the model)
* `defaultValues` - returns default values for attributes 
* `refClass` - returns the data class
* `tableName` - returns the name of the table where the data is stored
3. Register the model class (not the data class) at your `RPApplication` subclass:
```
app registerModel: ModelClass.
```

When in `RPControlPanel`:
- `Ctrl-n` to add a model
- `Ctrl-d` to remove a model.

# Setting up an Object

When in workspace:
```
app persistObjectBy: aValidJsonString from: ModelClass.
```

When in `RPControlPanel`:
- `Ctrl-o` to add an object
- `Ctrl-i` to remove an object