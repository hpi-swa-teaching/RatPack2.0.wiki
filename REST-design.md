## Create: ##

Can be performed both with PUT or POST in the following way:

> ### PUT ###
>
> Create a new resource with **newResourceId** as the identifier, under the /resources URI, or **collection**.
>
>     PUT /resources/<newResourceId> HTTP/1.1 
>
>
> ### POST ###
>
> Create a new resource under the /resources URI, or **collection**. Usually the identifier is returned by the server.
>
>     POST /resources HTTP/1.1

## Update: ##

Can **only** be performed with PUT in the following way:

> ### PUT ###
>
> Updates the resource with **existingResourceId** as the identifier, under the /resources URI, or **collection**.
>
>     PUT /resources/<existingResourceId> HTTP/1.1

# Explanation: #

When dealing with REST and URI as general, you have **generic** on the _left_ and **specific** to the _right_. The **generics** are usually called **collections** and the more **specific** itens can be called **resource**. Note that a **resource** can contain a **collection**.

http://stackoverflow.com/questions/630453/put-vs-post-in-rest