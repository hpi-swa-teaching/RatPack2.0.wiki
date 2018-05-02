
## General workflow to setup Models/Classes:
This is also explained [here](https://github.com/hpi-swa-teaching/RatPack2.0/wiki/Setting-up-an-Application#setting-up-a-model).
### setup Class:
           1. The instance variables are the Attributes for the REST Framework

### setup Model:
           1. Register your model at your RPApplication
                ->the model needs an existing class with instance variables named like the attributes for the model
                ->warnings:
                     -model with same name already registered
                     -model is unvalid
                   (hint:  Attributes are just the pure attribute names as String)