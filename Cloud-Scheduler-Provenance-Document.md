Cloud Scheduler is developed by the University of Victoria High Energy Physics Research Computing Group and their collaborators.

##Components and Licensing

Cloud Scheduler component's are all licensed as described in the [Cloud Scheduler README](https://github.com/hep-gc/cloud-scheduler/blob/master/README.md).

Cloud Scheduler Depends on:

 - Python 2.6+ for the agent and server.
 - An AMQP message broker, currently RabbitMQ, however any AMQP adherent system will work.

## Release and Deployment Criteria

Shoal's source code is released on GitHub at: https://github.com/hep-gc/shoal

Release of the production versions of Shoal are done at the discretion University of Victoria High Energy Physics Research Computing Group in consultation with the Shoal user community. The Shoal Server remains backwards compatible with agent and client where ever possible. We have not yet seen a case where we have been required to break this backwards compatibility.