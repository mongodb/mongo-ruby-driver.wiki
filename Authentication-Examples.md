Authentication Examples
======

MongoDB supports a wide variety of [authentication mechanisms](http://docs.mongodb.org/master/core/access-control/). The following examples demonstrate each of the authentication modes currently supported by the Ruby driver.

For more information about configuring your MongoDB server for each of these authentication mechanisms please see MongoDB's [online documentation](http://docs.mongodb.org/master/tutorial/enable-authentication/). 

For more detailed info on `Mongo::DB#authenticate()` please see the [API reference](http://api.mongodb.org/ruby/current/Mongo/DB.html#authenticate-instance_method).

MONGODB-CR
------
MONGODB-CR is the default authentication mechanism for MongoDB and all drivers. As is the case for all authentication mechanisms, credentials are handled by the client instance on a per-database level. 

```ruby
# basic authentication
client = MongoClient.new
db     = client['example']
db.authenticate('sally', 'secret')

# basic authentication from uri
uri    = 'mongodb://sally:secret@localhost:27017/example'
client = MongoClient.from_uri(uri)
```

When using MongoDB 2.4.x and the [delegated credentials](http://docs.mongodb.org/manual/reference/privilege-documents/#delegated-credentials) feature, you can log in using a separate source database with the examples below.

```ruby
# basic delegated authentication
client = MongoClient.new
db     = client['example']
db.authenticate('sally', 'secret', nil, 'source-db')

# basic delegated authentication from uri
uri    = 'mongodb://sally:secret@localhost:27017/example?authSource=source-db' 
client = MongoClient.from_uri(uri)
```

MONGODB-X509
------
_Requires MongoDB v2.6 or greater._

The MONGODB-X509 mechanism authenticates a username derived from the distinguished subject name of the X.509 certificate presented by the driver during SSL negotiation. This authentication method requires the use of SSL connections with certificate validation.

For more information about configuring X.509 authentication in MongoDB, please see [this tutorial](http://docs.mongodb.org/master/tutorial/configure-x509/).

```ruby
# basic X509 authentication
ssl_opts = {
  :ssl         => true,
  :ssl_verify  => true,
  :ssl_cert    => '/path/to/client.pem'
  :ssl_ca_cert => '/path/to/ca.pem'
}

client = Mongo::MongoClient.new('example.com', 27017, ssl_opts)
db     = client['example']
db.authenticate('<X509-derived-name>', nil, nil, '$external', 'MONGODB-X509')

# basic X509 authentication from uri
username   = '<X509-derived-name>'
host_port  = 'example.com:27017'
source     = '$external'
mechanism  = 'MONGODB-X509'

uri        = "mongodb://#{username}@#{host_port}/example?authSource=#{source}&authMechanism=#{mechanism}"
client     = MongoClient.from_uri(uri, ssl_opts)
```

SASL PLAIN (LDAP)
------
_Requires MongoDB Enterprise Edition v2.6 or greater._

MongoDB Enterprise Edition supports the SASL PLAIN authentication mechanism which allows you to delegate authentication using a Lightweight Directory Access Protocol ([LDAP](http://en.wikipedia.org/wiki/LDAP)) server. When using SASL PLAIN, passwords are sent to the server in plain text. For this reason, we strongly recommend enabling SSL when using SASL PLAIN as your authentication mechanism.

For more information about configuring SASL PLAIN authentication in MongoDB, please see [this tutorial](http://docs.mongodb.org/master/tutorial/configure-ldap-sasl-authentication/).

```ruby
# basic SASL PLAIN authentication
ssl_opts = {
  :ssl         => true,
  :ssl_verify  => true,
  :ssl_cert    => '/path/to/client.pem'
  :ssl_ca_cert => '/path/to/ca.pem'
}

client = MongoClient.new('example.com', 27017, ssl_opts)
db     = client['example']
db.authenticate('sally', 'secret', nil, '$external', 'PLAIN')

# basic SASL PLAIN authentication from uri
username   = 'sally'
password   = 'secret'
host_port  = 'example.com:27017'
source     = '$external'
mechanism  = 'PLAIN'

uri        = "mongodb://#{username}:#{password}@#{host_port}/example?authSource=#{source}&authMechanism=#{mechanism}"
client     = MongoClient.from_uri(uri, ssl_opts)
```