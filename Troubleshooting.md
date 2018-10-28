1. The secret module  
If server requires 'secret' module just remove all code which use it

2. After losing the connection to the base, no reconnection occurs  
Use fixed dbConnector.pyx as common/ripple/db/dbConnector.pyx