# FIFO Queue Connector

A connector the provides a FIFO queue based on object store. The data is stored in the configured object store. Hence if the object store is persistent, and the application is interrupted, when restarted the data will re-appear on the queue.

## Motivation

Why another FIFO queue when Mule provides the VM connector out of the box? This connector works brilliantly well. No dispute there, but the VM connector does not retain its FIFO feature when used on CloudHub with persistency turned on.

Some use cases, such as processing update messages, need to processed in order. Otherwise an older update might overwrite a newer update. If the flow is asynchronous, and message loss is not acceptable, this is not achievable on CloudHub unless some external transport is used.

## Features

### 

```xml
<fifo-queue:put queue="queue1" config-ref="fifoQueueConnector"/>
```

```xml
<fifo-queue:take queue="queue1" config-ref="fifoQueueConnector"/>

```xml
<fifo-queue:peek queue="queue1" config-ref="fifoQueueConnector"/>

```xml
<fifo-queue:mark-error queue="queue1" config-ref="fifoQueueConnector"/>

```xml
<fifo-queue:resolve-error queue="queue1" config-ref="fifoQueueConnector"/>

```xml
<fifo-queue:status queue="queue1" config-ref="fifoQueueConnector"/>
```
```xml
<fifo-queue:peek-listener queue="queue1" config-ref="fifoQueueConnector"/>
```

```xml
<fifo-queue:take-listener queue="queue2" config-ref="fifoQueueConnector"/>
```

```xml
<fifo-queue:peek-all-listener config-ref="fifoQueueConnector" />
```

```xml
<fifo-queue:take-all-listener config-ref="fifoQueueConnector" />
```