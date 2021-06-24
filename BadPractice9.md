## Description
Spring will not call the destruction method for those beans with prototype scope.
So, `destroy()` in a bean + `destroy-method` attribute in XML configuration file would not be needed.

## Solutions

## Reference List
Pro Spring 5 - chapter 4 (139 page)