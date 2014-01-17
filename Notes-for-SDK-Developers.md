This SDK runs on [Guzzle](http://docs.guzzlephp.org/en/latest/), so it's best to review that codebase -- including any related concepts like cURLMulti and HTTP clients -- before making any major contributions.

- A **client** object (an instance of [ClientInterface](https://github.com/guzzle/guzzle/blob/master/src/Guzzle/Http/ClientInterface.php)) issues and receives HTTP connections to the API.

- A **service** object (an instance of [ServiceInterface](https://github.com/rackspace/php-opencloud/blob/master/lib/OpenCloud/Common/Service/ServiceInterface.php)) is created by a client and handles the necessary logic for that Rackspace/OpenStack service.

- A **resource model** object (often an instance of [PersistentObject](https://github.com/rackspace/php-opencloud/blob/master/lib/OpenCloud/Common/PersistentObject.php), but not necessarily) is created by a service, and encapsulates the logic for a ReST resource.