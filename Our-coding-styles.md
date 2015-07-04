## Coding style

- always leave whitespace between variable and right hand side `foo := 'bar'`
- don't use C-style blocks   
    DON'T:
    
        aCollection do: [:item
            item ....
        ]

    DO:

        aCollection do: [:item
                item ...] 


- every method should look somehow like this:

        methodName
        " ... optional comment ... "

            | foo bar |
            foo := 0.
    
            ^ foo
    

    
