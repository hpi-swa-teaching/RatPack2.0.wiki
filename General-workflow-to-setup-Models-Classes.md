
## General workflow to setup Models/Classes:
### setup Class:
           1. The instance variables are the Attributes for the REST Framework

### setup Model:
           1. Register your model at your RPApplication
                ->the model needs an existing class with instance variables named like the attributes for the model
                ->warnings:
                     -model with same name already registered
                     -model is unvalid
                   (hint:  Attributes are just the pure attribute names as String)