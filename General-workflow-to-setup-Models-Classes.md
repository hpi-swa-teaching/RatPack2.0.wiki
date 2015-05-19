
##General workflow to setup Models/Classes:
###setup Class:
           1. Make your class a sub-class of RPClass
           1.1 All Attributes/Methods you want to be reachable from RPApplication set the Prefix REST
                   (exmpl.:    Attributename: test   methodname: RESTtest    )
           2. Register your model at your RPApplication
                   (hint:  Attributes are just the pure attribute names as String)
