# Contract parameters

We have added the following parameters in the java class 
- implementing (string array)
- termination (string array)
- exchanges (string array)
and we stopped using the "clauses" parameter.
The exchanges parameter is a string array. Each string represents the fields content of an exchange, separated by #, that is to say from#what#to#when#how#details.

In the javascript page, Contracts.js, we renamed the directive "clause" into "exchange", just like the html page.
We have 2 arrays for the parties : one contains objects with key (id) and value (name), the other one contains string for the id. In the same way, we have 2 arrays for the exchanges : one contains objects with from, what, to, when, how, details parameters; the other one contains string looking like from#what#to#when#how#details.
