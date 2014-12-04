## Meeting the challenges of modern mobile messaging with XMPP

XMPP has existed since 1999 to power a wide range of open­-standard and open-­systems communication applications, particularly instant messaging. But is it up to facing the challenges presented by the modern mobile era, where users often have multiple devices – desktop computers, smartphones and tablets – with manufacturers eager to release new classes of mobile devices, and application developers all the time seeking to invent innovative and disruptive apps and services? Due to the nature of mobile networks, and the fact that users may be moving around while they are using a chat application, losing reception can result it lost connectivity and lost messages. Users switching between devices also expect to have their chats synchronised, so that they can pick up where they left off on a different device, while having a complete history of their conversations available to them. Some commenters have noted that XMPP was not designed for modern­-day smartphone-­based instant messaging. However, as an alternative to proprietary IM contenders, XMPP still remains the best available tool to bring fully featured instant messaging systems to the market in a minimal amount of time while adhering to open standards.

### Extending XMPP

XMPP is extendible by design, with extension protocols (XEPs) being developed and standardised to meet requirements beyond the core technology. A number of these can be employed to provide a seamless experience to mobile users, such as stream management, message carbons, and archive management. Using a combination of these extensions, one may be able to adequately address these challenges that the mobile environment (or a combination of desktop and mobile) presents.

### Actively managing a live stream

In a system that doesn’t actively manage user sessions, losing connectivity could cause messages to be lost, since the sender doesn't know whether the message has been delivered. **Stream management** (XEP-­0198) addresses this by allowing both the server and the client to request an acknowledgement on each sent message (or group of messages), to determine whether a message has been delivered. This mechanism (which works by including sequence numbers in the acknowledgements) also makes it possible to re­-send messages that weren't delivered previously when connectivity is restored.

### ￼Complete engagement across devices

It has become common for users to switch between devices, such as a desktop computer both at home and work, as well as a smartphone or tablet. With mobile devices being just as important as desktop computers for conducting business and personal communications, users expect all of their devices to display complete, up-­to-­date conversations with the latest messages on both sides. For devices that are online simultaneously, this can be achieved with **message carbons** (XEP-­0280). Many XMPP servers handle messages sent to a JID with no resource (a so-­called "bare" JID) by delivering it only to the resource with the highest priority for the target user, whereas others would deliver it to all the online resources for the user. In the first case, the device with lower priority falls by the wayside; in the second, parts of the conversation will be incomplete and appear to be one-­sided when the user switches between devices. This could lead to confusion, misdirection, or annoyance. Implementing message carbons can be used to ensure that all devices get both sides of all conversations.

### Message history and synchronisation

While message carbons can be used for keeping all online devices up to date, offline devices that only come online at a later point should ideally show the full conversation as well. To synchronise conversation history seamlessly between multiple devices and clients, messages need to be retrieved from a server. **Message archive management** (XEP-­0313) defines a protocol to query and control an archive of messages stored on a server. This feature is also useful for clients that do not support local history storage.

## MongooseIM 1.5

Meeting these challenges that are imposed by the mobile era of instant messaging, MongooseIM by Erlang Solutions is platform for building high-­performance messaging systems leveraging XMPP. MongooseIM 1.5 delivers features that focus on bringing reliable, scalable XMPP messaging to mobile users and helping developers build the feature­rich mobile applications that users demand. The latest release adds support for **message carbons**, enabling a seamless experience across all devices by letting users view the full conversation on any device that is online. MongooseIM also supports **stream management** (added in the previous major release, MongooseIM 1.4) and **message archive management** (added in MongooseIM 1.3).

### Advanced message processing

As instant messaging continues to evolve and find increasingly complex uses, situations emerge where stricter delivery semantics are necessary. **Advanced message processing** ￼(XEP­-0079) is a protocol extension that enables end-­point entities to request or perform advanced processing of XMPP messaging stanzas. When a user has multiple resources (such as clients on both a work and home desktop, and smartphone or tablet clients), **reliable data transport** ensures that messages are delivered strictly to only the specified resource, instead of the default resource (that is, the one with the highest priority). In environments where timing is of the essence (for example, when the content of a message would no longer be relevant after a certain time), using **time­-sensitive messages** provides the ability to specify that messages should be delivered before a specified time and not after. And in complement to the features that can be provided by storing messages in an archive, **transient messages** stipulate that messages that couldn't be delivered to the recipient right away should not be stored offline for later delivery. MongooseIM 1.5 implements central features of the advanced message processing protocol extension, allowing message processing according to specific conditions and rules.

### A reliable, scalable platform

With the continued growth of instant messaging comes the increased need for handling a large number of resources and messages, high availability, scalability and security. MongooseIM has always excelled at providing a platform for building high­volume, scalable instant messaging solutions, and MongooseIM 1.5 introduces more features aimed at meeting the needs of innovative communications systems.

* MongooseIM 1.5 enforces **TLS connections**, and rejects clients using legacy SSL connections. While SLL has historically formed the core of internet security, it is now considered insecure. The latest version, SSL 3.0, has a flaw that could allow an attacker to decrypt information. Fallback to SSL 3.0 exists in many systems for the sake of interoperability, but by disabling this fallback mechanism and enforcing TLS connections, MongooseIM 1.5 will make such downgrade attacks impossible.

* A new MongooseIM module provides the ability connect with an **external REST API** and delegate the authentication operations to it whenever possible. This module can be especially useful for users maintaining their own, central user database that is shared with other services. It is ideal for when the client application uses a custom authentication token and MongooseIM has to validate it externally.

* MongooseIM 1.5 allows **reloading the configuration at runtime**, making it possible to change the MongooseIM server’s configuration and apply the changes without having to stop and restart the server. This will prevent users disconnecting or experiencing delays that might be caused by a large number of users reconnecting simultaneously.

* With scalability and the ability to add nodes being key features of MongooseIM, the **clustering** procedure is now further simplified, with new commands to add nodes to a cluster or remove them.

* For message archive management, MongooseIM 1.5 adds a backend for **Apache Cassandra** to complement existing support for MySQL, PostgreSQL, and others.

### Putting it all together

It is possible to meet today's challenges of bringing XMPP to the world of mobile instant messaging while remaining committed to open standards. MongooseIM 1.5 delivers features that focus on bringing reliable, scalable XMPP messaging to mobile users and helping developers build the feature-­rich mobile applications that users demand.