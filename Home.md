# SeleniumGridSample

Start hub using:
`java -jar selenium-server-4.0.0-alpha.jar hub`

The following would come in terminal:

16:57:47.434 INFO [EventBusConfig.createBus] - Creating event bus: org.openqa.selenium.events.zeromq.ZeroMqEventBus
16:57:47.511 INFO [BoundZmqEventBus.<init>] - XPUB binding to [binding to tcp://*:4442, advertising as tcp://192.168.1.5:4442], XSUB binding to [binding to tcp://*:4443, advertising as tcp://192.168.1.5:4443]
16:57:47.578 INFO [UnboundZmqEventBus.<init>] - Connecting to tcp://192.168.1.5:4442 and tcp://192.168.1.5:4443
16:57:47.582 INFO [UnboundZmqEventBus.<init>] - Sockets created
16:57:47.583 INFO [UnboundZmqEventBus.lambda$new$2] - Bus started
16:57:47.788 INFO [BoundZmqEventBus.<init>] - Event bus ready
16:57:47.863 INFO [Log.initialized] - Logging initialized @638ms to org.seleniumhq.jetty9.util.log.JavaUtilLog
16:57:47.936 INFO [Server.doStart] - jetty-9.4.z-SNAPSHOT; built: 2018-08-30T13:59:14.071Z; git: 27208684755d94a92186989f695db2d7b21ebc51; jvm 12+33
16:57:47.968 INFO [ContextHandler.doStart] - Started o.s.j.s.ServletContextHandler@776b83cc{/,null,AVAILABLE}
16:57:47.974 INFO [AbstractConnector.doStart] - Started ServerConnector@2abf4075{HTTP/1.1,[http/1.1]}{0.0.0.0:4444}
16:57:47.974 INFO [Server.doStart] - Started @749ms
17:15:22.152 INFO [LocalDistributor.add] - Added node af8e48b1-7390-4148-8ba8-1ef71a26994d.
17:15:22.166 INFO [Host.lambda$new$0] - Changing status of node af8e48b1-7390-4148-8ba8-1ef71a26994d from DOWN to UP. Reason: http://DESKTOP-IK89UHR:5555 is ok
17:28:32.770 INFO [LocalDistributor.add] - Added node f4ef9540-290e-48af-baa4-6dd9d7712a86.
17:28:32.775 INFO [Host.lambda$new$0] - Changing status of node f4ef9540-290e-48af-baa4-6dd9d7712a86 from DOWN to UP. Reason: http://abduls-mbp-2:5555 is ok
17:38:25.173 INFO [LocalDistributor.add] - Added node 6bdb597f-5d5d-4bb0-bef8-0717e590e49b.
17:38:25.181 INFO [Host.lambda$new$0] - Changing status of node 6bdb597f-5d5d-4bb0-bef8-0717e590e49b from DOWN to UP. Reason: http://DESKTOP-IK89UHR:5555 is ok


Note down the IP address:
> Connecting to tcp://192.168.1.5:4442 and tcp://192.168.1.5:4443

Make sure the node connected to same wifi router.
Start node using:
`java -jar selenium-server-4.0.0-alpha.jar node --detect-drivers --publish-events tcp://192.168.1.5:4442 --subscribe-events tcp://192.168.1.5:4443`
