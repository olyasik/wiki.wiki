1. Check whether mongo is installed in Code shell:

`mongo`

2. Install mongodb nodejs driver(client) in Code shell:

`npm install mongodb`

### Queries
find({note1: {$exists: true}})

### Convert a Standalone to a Replica Set
https://docs.mongodb.com/manual/tutorial/convert-standalone-to-replica-set/

1. Shut down the standalone mongod instance in iTerm:

`brew services stop mongodb`

2. Restart the instance:

`mkdir /Users/olganee/Development/mongoFiles`
`mongod --port 27017 --dbpath /Users/olganee/Development/mongoFiles --replSet rs0 --bind_ip localhost`

3. Connect a mongo shell to the mongod instance:

`mongo`

3. In Mongo shell, use rs.initiate() to initiate the new replica set:

`rs.initiate()`





