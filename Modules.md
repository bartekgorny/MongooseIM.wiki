MongooseIM provides a wide range of pluggable modules, that implement various XEPs (like `mod_muc`) and custom functionalities (e.g. `mod_metrics`).

## Module list
Some of the modules feature `iqdisc` parameter. It defines the method of handling incoming IQ stanzas. Please refer to [[IQ handlers]] for more information. Valid values: `no_queue`, `one_queue`, `{queues, N}`, `parallel`. Default: `one_queue`.

### [[mod_admin_extra]]
Significantly extends `mongooseimctl` script capabilities. 

### [[mod_adhoc]]
Implements [XEP-0050 (Ad-Hoc Commands)](http://xmpp.org/extensions/xep-0050.html). 

### [[mod_bosh]]
Allows users to connect to MongooseIM using BOSH (Bidirectional-streams Over Synchronous HTTP)

### [[mod_carboncopy]]
Implements [XEP-0280 (Message Carbons)](http://xmpp.org/extensions/xep-0280.html).

### [[mod_disco]]
Implements [XEP-0030 (Service Discovery)](http://xmpp.org/extensions/xep-0030.html).

### [[mod_last and mod_last_odbc]]
Implements [XEP-0012 (Last Activity)](http://xmpp.org/extensions/xep-0012.html). 

### [[mod_mam]]
Implements revision 0.2 of [XEP-0313 (Message Archive Management)](http://xmpp.org/extensions/attic/xep-0313-0.2.html). 

### [[mod_metrics]]
Enables the gathering various XMPP-related statistics.

### [[mod_muc]]
Implements [XEP-0045 (Multi-User Chat)](http://xmpp.org/extensions/xep-0045.html). 

### [[mod_muc_log]]
Implements a logging subsystem for [[mod_muc]].

### [[mod_offline]]
Provides offline storage compliant with [XEP-0160 (Best Practices for Handling Offline Messages)](http://xmpp.org/extensions/xep-0160.html).

### [[mod_privacy]]
This module implements [XEP-0016 (Privacy Lists)](http://xmpp.org/extensions/xep-0016.html).

### [[mod_private]]
Implements [XEP-0049 (Private XML Storage)](http://xmpp.org/extensions/xep-0049.html)

### [[mod_register]]
Implements [XEP-0077 (In-Band Registration)](http://xmpp.org/extensions/xep-0077.html).

### [[mod_roster_odbc]]
Roster support, specified in [RFC 6121](http://xmpp.org/rfcs/rfc6121.html). Includes support for [XEP-0237 (Roster Versioning)](http://xmpp.org/extensions/xep-0237.html).

### [[mod_shared_roster_ldap]]
This module, when enabled, will inject roster entries fetched from LDAP. 

### mod_sic
Implements [XEP-0279 (Server IP Check)](http://xmpp.org/extensions/xep-0279.html). It allows clients to ask the server, what is the client IP and port from the server's perspective.

**Options:**

* **iqdisc**

### mod_stream_management

Enables [XEP-0198 (Stream Management)](http://xmpp.org/extensions/xep-0198.html) functionality. It is implemented mostly in `ejabberd_c2s`, this module is just a "starter".

**Options:**

* **buffer_max** (default: 100) - Buffer size for messages yet to be acknowledged.
* **ack_freq** (default: 1) - Frequency of server-side acks, e.g. 1 means an ack after each stanza, 3 means an ack after each 3 stanzas.
* **resume_timeout** (default: 600) - Timeout for the session resumption. Sessions will be removed after the specified number of seconds.

### mod_vcard

Provides support for VCards, as specified in [XEP-0054 (vcard-temp)](http://xmpp.org/extensions/xep-0054.html) and [XEP-0055 (Jabber Search)](http://xmpp.org/extensions/xep-0055.html).

**Options:**

* **iqdisc**
* **host** (string, default: `"vjud.@HOST@"`) - Domain of VCard User Directory. Used for searching. `@HOST@` is replaced with domain(s) supported by the cluster.
* **search** (boolean, default: `true`) - Enables/disables the domain set in previous option. `false` makes searching for users impossible.
* **backend** (atom, default: `mnesia`) - VCard storage backend. Valid values are `ldap`, `odbc` and `mnesia`. **Warninig:** LDAP backend is read-only.
* **matches** (`inifnity` or positive integer, default: 30) - Maxmimum search results to be returned to the user.

**Mnesia & ODBC-specific options:**

* **allow_return_all (boolean, default: `false`) - Enabling this option allows user to get all directory entries by submitting empty search query.

**Mnesia-specific options:**

* **search_all_hosts** (boolean, default: `true`) - Searches will apply to all supported domains, not only to the current one.

**LDAP-specific options:**

* **ldap_vcard_map** (list of `{VCardField, LDAPPattern, LDAPField}`, default: see description) - Mappings between VCard and LDAP fields. For the default setting, please see `[MongooseIM root]/apps/ejabberd/src/mod_vcard_ldap.erl`, line 74.
* **ldap_search_fields** (list of `{SearchField, LDAPField}`, default: see description) - Mappings between the human-readable search fields and LDAP fields. For the default setting, please see `[MongooseIM root]/apps/ejabberd/src/mod_vcard_ldap.erl`, line 96.
* **ldap_search_reported** (list of `{SearchField, VCardField}`, default: see description) - Mappings between the human-readable search fields and VCard fields. For the default setting, please see `[MongooseIM root]/apps/ejabberd/src/mod_vcard_ldap.erl`, line 109.

### mod_websockets

If you'd like to use the Websocket connections, it is required to enable it both in [`listen` section of `ejabberd.cfg`](Listener-modules) and as a module. Websockets are enabled by default.

**No options for this module**