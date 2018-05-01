## Coding style

- always leave whitespace between variable and right hand side `foo := 'bar'`
- access instance variables with `self <var>`, not `<var>`
- don't use C-style blocks   
    DON'T:
        
```smalltalk
        aCollection do: [:item |
            item ....
        ]
```
    DO:

```smalltalk
        aCollection do: [:item |
                item ...] 
```

- every method should look somehow like this:


```smalltalk
        methodName
        " ... optional comment ... "

            | foo |
            foo := 0.
            self bar: foo
    
            ^ foo
```

- a pragma handler should look similar to this example:

```smalltalk
        handleRequestForIndex

            <get: '/index'>
            ^ 'Hello World'
```

Style of a method of a rest API 

    
