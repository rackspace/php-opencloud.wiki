This SDK runs on [Guzzle](http://docs.guzzlephp.org/en/latest/), so it's best to review that codebase -- including any related concepts like cURLMulti and HTTP clients -- before making any major contributions.

A client object issues and receives HTTP connections to the API.

A service object is created by a client and handles the necessary logic for that Rackspace/OpenStack service.

A resource model object is created by a service, and encapsulates the logic for a ReST resource.