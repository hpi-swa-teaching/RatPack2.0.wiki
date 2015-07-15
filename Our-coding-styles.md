## Coding style

- always leave whitespace between variable and right hand side `foo := 'bar'`
- access instance variables with `self <var>`, not `<var>`
- don't use C-style blocks   
    DON'T:
    
        aCollection do: [:item |
            item ....
        ]

    DO:

        aCollection do: [:item |
                item ...] 


- every method should look somehow like this:


        methodName
        " ... optional comment ... "

            | foo |
            foo := 0.
            self bar: foo
    
            ^ foo


- a pragma handler should look similar to this example:


        handleRequestForIndex

            <get: '/index'>
            ^ 'Hello World'

Style of a method of a rest API 

    
