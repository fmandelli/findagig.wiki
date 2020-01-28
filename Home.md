## Architecture

That's the main idea: A Service that would consume gigs schedule from some external source and create some new service to the client, once this data is in its domain.

 ![main architecture](https://cutt.ly/1rR7kLg)

1. A Load Gigs Batch job will regularly consume data from some external source
2. The detected gigs are threat as events and published on a Message Broker
3. A Gigs Consumer will asyncrosly consume and persist the new or changed events
4. A user will use some http api to access the gigs