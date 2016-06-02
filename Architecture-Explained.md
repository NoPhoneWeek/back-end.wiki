# Architecture explained!

![](http://i.imgur.com/Yhtukul.png)

The system is designed in a way that allows the system to scale horizontally to a theoretical infinite amount because if this project does take off in the way in which I believe it will, we do **not** want to damage the user experience because of server overloads.

### How?

So the front end depicted in my design is technology agnostic, it could refer to the web app or the mobile app that is not important it just needs to be something making API calls to the system. The API calls are made to a load balancing server which then distributes the load of the API calls across the various API servers.

These API servers then make calls to the messaging layer (Redis) which distributes its load across its many servers (in a Master with many slaves fashion) and then the messaging layer will store the data into a database (Redis will also keep all the databases in-sync if we end up having more than one database for scaling and/or uptime reasons).