MongooseIM provides a wide range of pluggable modules, that implement various XEPs (like `mod_muc`) and custom functionalities (e.g. `mod_metrics`).

## Module list

Some of the modules feature `iqdisc` parameter. It defines the method of handling incoming disco IQ stanzas. Please refer to [[IQ handlers]] for more information. Valid values: `no_queue`, `one_queue`, `{queues, N}`, `parallel`. Default: `one_queue`.

### [[mod_admin_extra]]

Significantly extends `mongooseimctl` script capabilities. 


### mod_adhoc

Implements [XEP-0050 (Ad-Hoc Commands)](http://xmpp.org/extensions/xep-0050.html). It is sometimes desirable to allow XMPP users execute various commands on the server side. 

**Options:**

* **iqdisc**
* **report_commands_node** (boolean, default: `false`) - determines whether the Ad-Hoc Commands should be announced upon Service Discovery

### mod_bosh

If you want to use BOSH, it is required to enable it both in [`listen` section of `ejabberd.cfg`](wiki/Listener-modules) and as a module.

**Options:**

* **inactivity** (positive integer or `infinity`, default: 30) - Maxmimum allowed inactivity time for a BOSH connection. Please note that a long-polling request is not considered to be an inactivity.
* **max_wait** (positive integer or `infinity`, default: `infinity`) - This is the longest time (in seconds) that the connection manager will wait before responding to any request during the session.
* **server_acks** (boolean, default: `false`) - Enables/disables [acks](http://xmpp.org/extensions/xep-0124.html#ack-request) sent by server.
* **backend** (atom, default: `mnesia`) - Backend used for storing BOSH session data. `mnesia` is the only supported value.
* **maxpause** (positive integer, default: 120) - Maximum allowed pause in seconds (e.g. to switch between pages and then resume connection) to request by client-side.

### mod_carboncopy
See the [[mod_carboncopy module documentation]].


### mod_disco

Implements [XEP-0030 (Service Discovery)](http://xmpp.org/extensions/xep-0030.html). The module itself only provides the essential disco interface, the actual capabilities announced by Service Discovery are gathered via executing a fold-type hook.

**Options:**

* **iqdisc**
* **extra_domains** (list of binaries, default: `[]`) - Adds domains that are not registered with other means to a local item announcement
* **server_info** (list of tuples `{[Module] | all, Name, [URL]}`, default: `[]`) - Adds extra disco information to chosen or all modules. Example: `{server_info, [{all, "abuse-address", ["admin@example.com"]}, {[mod_muc, mod_disco], "friendly-spirits", ["spirit1@localhost", "spirit2@localhost"]}]}`

### mod_last(_odbc)

Implements [XEP-0012 (Last Activity)](http://xmpp.org/extensions/xep-0012.html). Use with caution, as it was observed that a user disconnect spike might result in overloading the database with "last activity" writes.

**Options:**

* **iqdisc**

### mod_mam

Implements [XEP-0313 (Message Archive Management)](http://xmpp.org/extensions/xep-0313.html). It is a highly customizable module, that requires some skill and knowledge to operate properly and efficiently.

**Options:**

* **mod_mam_odbc_prefs, mod_mam_mnesia_prefs, mod_mam_dirty_prefs**

Consider the process as a kind of recipe. For each step you can enable none ("optional"), one ("single") or more ("multi") modules, according to instructions. Provided there are any, please use the options described in a specific step. All config parameters are boolean, so you can enable them by adding an atom to the configuration list, e.g. `{mod_mam_odbc_arch, [pm, no_writer]}`

#### Step 1 (multi)

* **mod_mam** + **mod_mam_odbc_arch** - Enables support for client-to-client archive.
* **mod_mam_muc** + **mod_mam_muc_odbc_arch** - Enables support for groupchats archive.

If you haven't chosen any of the above, skip the next part.

**Options:**

* **mod_mam_odbc_arch**
  * `pm` (mandatory when `mod_mam` enabled) - Enable archiving user-to-user messages
  * `muc` (optional) - Enable group chat archive, mutually exclusive with `mod_mam_muc_odbc_arch`. **Not recommended**, `mod_mam_muc_odbc_arch` is more efficient.

* **mod_mam_odbc_arch**, **mod_mam_muc_odbc_arch**
  * `no_writer` - Disables default synchronous, slow writer and uses async one (step 5 & 6) instead.

#### Step 2 (mandatory)

* **mod_mam_odbc_user** - Maps archive ID to integer.

**Options**

* `pm` - Mandatory when `mod_mam` enabled.
* `muc` - Mandatory when `mod_mam_muc` enabled.

#### Step 3 (optional, recommended)

* **mod_mam_cache_user** - Enables Archive ID -> integer mappings cache.

**Options**

* `pm` - Optional, enables cache for user-to-user messaging, works only with `mod_mam` enabled.
* `muc` - Optional, enables cache for group chat messaging, works only with `mod_mam_muc` enabled.

#### Step 4 (single, optional)

Skipping this step will make mod_mam archive all the messages and users will not be able to set their archiving preferences. It will also increase performance.

* **mod_mam_odbc_prefs** - User archiving preferences saved in ODBC. Slow and not recommended, but might be used to simplify things and keep everything in ODBC.
* **mod_mam_mnesia_prefs** - User archiving preferences saved in Mnesia. Recommended in most deployments, could be overloaded with lots of users updating their preferences at once.
* **mod_mam_mnesia_dirty_prefs** - User archiving preferences saved in Mnesia and accessed without transactions. There's a small risk of inconsistent (in a rather harmless way) state of preferences table. Provides best performance.

**Options:** (common for all three modules)

* `pm` - Optional, enables MAM preferences for user-to-user messaging, works only with `mod_mam` enabled.
* `muc` - Optional, enables MAM preferences for group chat messaging, works only with `mod_mam_muc` enabled.

#### Step 5 (single, optional, recommended, requires `mod_mam` module enabled and `no_writer` option set in `mod_mam_odbc_arch`)

Enabling asynchronous writers will make debugging more difficult.

* **mod_mam_odbc_async_writer** - Asynchronous writer, will insert batches of messages.
* **mod_mam_odbc_async_pool_writer** - Asychronous writer, will insert batches of messages, grouped by archive ID.

**Options:** (common for both modules)
* `pm` - Optional, enables the chosen writer for user-to-user messaging, works only with `mod_mam` enabled.
* `muc` - Optional, enables the chosen writer for group chat messaging, use only when `mod_mam_odbc_arch` has `muc` enabled. **Not recommended**.

#### Step 6 (single, optional, recommended, requires `mod_mam_muc` module enabled and `no_writer` option set in `mod_mam_muc_odbc_arch`)

Enabling asynchronous writers will make debugging more difficult.

* **mod_mam_muc_odbc_async_writer** - Asynchronous writer, will insert batches of messages.
* **mod_mam_muc_odbc_async_pool_writer** - Asychronous writer, will insert batches of messages, grouped by archive ID.

### mod_metrics

Adding this module will enable gathering various XMPP-related statistics. The complete list can be fetched with HTTP GET request to metrics URL (see [`listen` section of `ejabberd.cfg`](wiki/Listener-modules)). They are also listed in `[MongooseIM root]/apps/ejabberd/src/mod_metrics.erl`, line 50.

Please also check [metrics wiki page](REST-interface-to-folsom-metrics) for more information.

**No options for this module**

### mod_muc

Implements [XEP-0045 (Multi-User Chat)](http://xmpp.org/extensions/xep-0045.html). It's a common XMPP group chat solution. This extension consists of two Erlang modules: `mod_muc` and `mod_muc_room`, the latter being the room code itself. Only `mod_muc` is enabled in config file though.

**Options:**

* **host** (string, default: `"conference.@HOST@"`) - Domain for MUC service to reside under. `@HOST@` is replaced with each served domain.
* **access** (atom, default: `all`) - Access Rule to determine who is allowed to use MUC service.
* **access_create** (atom, default: `all`) - Who is allowed to create rooms.
* **access_admin** (atom, default: `none`) - Who is the administrator in all rooms.
* **access_persistent** (atom, default: `all`) - Who is allowed to make the rooms persistent. In order to change this parameter, the user must not only match the Access Rule but also be the owner of the room.
* **history_size** (non-negative integer, default: 20) - Room message history to be kept in RAM. After node restart, the history is lost.
* **room_shaper** (atom, default: `none`) - Limits per-room data throughput with shaper.
* **max_room_id** (atom or positive integer, default: `infinite`) - Maximum room username length (in JID).
* **max_room_name** (atom or positive integer, default: `infinite`) - Maximum room name length.
* **max_room_desc** (atom or positive integer, default: `infinite`) - Maximum room description length.
* **min_message_interval** (non-negative integer, default: 0) - Minimal interval (in seconds) between messages processed by the room.
* **min_presence_interval** (non-negative integer, default: 0) - Minimal interval (in seconds) between presences processed by the room.
* **max_users** - (positive integer, default: 200) - Absolute maximum user count per room on the node.
* **max_users_admin_threshold** (positive integer, default: 5) - Absolute maximum administrator count per room on the node.
* **user_message_shaper** (atom, default: `none`) - Shaper for user messages processed by a room (global for the room).
* **user_presence_shaper** (atom, default: `none`) - Shaper for user presences processed by a room (global for the room).
* **max_user_conferences** (non-negative, default: 10) - Specifies the number of rooms that a user can occupy simultaneously.
* **default_room_options** (list of key-value tuples, default: `[]`) - List of room configuration options to be overridden in initial state.
  * **title** (binary, default: `<<>>`) - Room title.
  * **description** (binary, default: `<<>>`) - Room description.
  * **allow_change_subj** (boolean, default: `true`) - Allow all occupants to change room subject.
  * **allow_query_users** (boolean, default: `true`) - Allow occupants to send IQ queries to other occupants.
  * **allow_private_messages** (boolean, default: `true`) - Allow private messaging between occupants.
  * **allow_visitor_status** (boolean, default: `true`) - Allow occupants to use text statuses in presences. When disabled, text is removed by the room before broadcasting.
  * **allow_visitor_nickchange** (boolean, default: `true`) - Allow occupants to change nicknames.
  * **public** (boolean, default: `true`) - Room is included in the list available via Service Discovery.
  * **public_list** (boolean, default: `true`) - Member list can be fetched by non-members.
  * **persistent** (boolean, default: `false`) - Room will be stored in DB and survive even when last occupant leaves or node is restarted.
  * **moderated** (boolean, default: `true`) - Only occupants with "voice" can send group messages.
  * **members_by_default** (boolean, default: `true) - All new occupants are members by default (unless they have different affiliation assigned).
  * **members_only** (boolean, default: `false`) - Only users with member affiliation can join the room.
  * **allow_user_invites** (boolean, default: `false`) - Allow ordinary members to send mediated invitations.
  * **password_protected** (boolean, default: `false`) - Room is protected with password.
  * **password** (binary, default: `<<>>`) - Room password is required upon joining. This option has no effect when `password_protected` is `false`.
  * **anonymous** (boolean, default: `true`) - Room is anonymous, meaning occupants can't see each others real JIDs, except for room moderators.
  * **max_users** (positive integer, default: 200) - Maximum user count per room. Admins and room owner are not affected.
  * **logging** (boolean, default: `false`) - Enables logging of room events (messages, presences) to file on disk. Uses `mod_muc_log`.

### mod_muc_log

A logging submodule for `mod_muc`. It is described in a separate subsection, because it has to be explicitly configured. It writes room-related information (configuration) and events (messages, presences) to files on disk.

**Options:**

* **outdir** (string, default: `"www/muc"`)
* **access_log** (atom, default: `muc_admin`)
* **dirtype** (atom, default: `subdirs`) - Specifies log directory structure.
  * **subdirs** - Module will use the following directory structure: `[Logs root]/[dirname]/YYYY/MM/` with file names being `DD.[extension]`.
  * **plain** - Module will use the following directory structure: `[Logs root]/[dirname]/` with file names being `YYYY-MM-DD.[extension]`.
* **dirname** (atom, default: `room_jid`) - Specifies directory name created for each room.
  * **room_jid** - uses room bare JID.
  * **room_name** - uses room name from its configuration.
* **file_format** (atom, default: `html`)
  * **html** - The output is a fancy-formatted HTML page.
  * **plaintext** - Just a text file, better suited for processing than HTML.
* **css_file** (binary or atom, default: `false`)
  * **false** - uses default styles for HTML logs.
  * **<<"path to custom CSS file">>** - links custom CSS inside HTML logs.
* **timezone** (atom, default: `local`)
  * **local** - Uses local server timezone in dates written into the logs.
  * **universal** - Uses GMT in dates written into the logs.
* **top_link** (default: `{"/", "Home"}) - Allows setting custom link at the top of HTML log file. First tuple element is the link target and the second one is the text to be displayed. You can put any HTML instead of just plain text.
* **spam_prevention** (boolean, default: `true`) - When enabled, MongooseIM will enforce `rel="nofollow"` attribute in links sent by user and written to MUC logs.

### mod_offline

Provides the offline storage compliant with [XEP-0160 (Best Practices for Handling Offline Messages)](http://xmpp.org/extensions/xep-0160.html). It stores messages (only!) when recipient has no online resources. It is not well suited for applications supporting multiple user devices, because anything saved in DB, can be retrieved only once, so the message history is not synchronised between devices. Although `mod_offline` may be sufficient in some cases, it is preferable to use the `mod_mam`.

**Options:**

* **access_max_user_messages** (atom, default: `max_user_offline_messages`) - Access Rule to use for limiting storage size per user.
* **backend** (atom, default: `mnesia`) - Storage backend. Currently only `mnesia`, `odbc` and `odbc_legacy` are supported. `odbc` uses a new table in SQL named `offline_message` and `odbc_legacy` uses `spool` table. For new installations, use `odbc`. `odbc_legacy` should be used only for deployments dated before Feb 2014, (most likely they only have `spool`). The main difference between them is that the new one uses `blob` data type and old one uses `text`. As of now no differences in performance between the two have been documented.

### mod_privacy

Implementation of [XEP-0016 (Privacy Lists)]. This extension allows user to e.g. block other users or hide their presence.

**Options:**

* **iqdisc**
* **backend** (atom, default: `mnesia`) - Storage backend. Currently supported are `mnesia` and `odbc`.

### mod_private

Implements [XEP-0049 (Private XML Storage)](http://xmpp.org/extensions/xep-0049.html), allowing users to store custom XML data in server database. Used e.g. for storing roster groups separator.

* **iqdisc**
* **backend** (atom, default: `mnesia`) - Storage backend. Currently `mnesia`, `odbc` and `mysql` ate supported . `mysql` uses MySQL-specific queries so in some cases it is more efficient than generic `odbc`.

### mod_register

Implements [XEP-0077 (In-Band Registration)](http://xmpp.org/extensions/xep-0077.html), allowing users to register on their own.

**Options:**

* **iqdisc**
* **access** (atom, default: `all`) - Defines which ACL should be used for checking if a chosen username is allowed for registration.
* **welcome_message** (`{Subject :: string(), Body :: string()}`, default: `{"", ""}`) - Body and subject of `<message>` stanza sent to new users.
* **registration_watchers** (list of binaries, default: `[]`) - List of JIDs, which should receive `<message>` notification about every successful registration.
* **access_from** (atom, default: `none`) - Allow registrations from existing C2S connections or S2S, that match specified ACL. **Use with caution!**
* **password_strength** (non-negative integer, default: 0) - Specify minimal entropy of allowed password. Entropy is measured with `ejabberd_auth:entropy/1`. Recommended minimum is 32.
* **ip_access** (list of `{deny|allow, StringIP|StringSubnet, default: `[]`) - Access list for specified IPs or networks. Default value allows registration from every IP.
  * **Example 1**: `{allow, "127.0.0.1"}` - Allows registrations from localhost.
  * **Example 2**: `{deny, "10.20.0.0/16"}` - Denies registration from network 10.20.0.0 with mask 255.255.0.0.

### mod_roster(_odbc)

Roster support, specified in [RFC 6121](http://xmpp.org/rfcs/rfc6121.html). Includes support for [XEP-0237 (Roster Versioning)](http://xmpp.org/extensions/xep-0237.html). It can sometimes become quite a heavyweight feature, so there is an option to disable it. This module comes in two flavours: Mnesia and ODBC. It is not yet possible to switch backends by using the `backend` option, like in case of some other modules. Backend is changed by enabling either `mod_roster` (i.e. Mnesia) or `mod_roster_odbc`.

**Options:**

* **iqdisc**
* **versioning** (boolean, default: `false`) - Turn on/off support for Roster Versioning.
* **store_current_id** (boolean, default: `false`) - Stores last roster hash in DB (used in Roster Versioning). Improves performance but should be disabled, when shared rosters are used.

### mod_shared_roster_ldap

This module, when enabled, will inject roster entries fetched from LDAP. It might get quite complicated to configure it properly, so fasten your seatbelts and prepare for a ride. :)

When default value for an option is defined with "top-level/XXX", it means that default value is equal to top-level parameter in `ejabberd.cfg` of the same name. If such is not defined, XXX becomes the default value.

**Options (attributes):**

* **ldap_groupattr** (string, default: `"cn"`) - Attribute providing a group name.
* **ldap_groupdesc** (string, default: value of `ldap_groupattr`) - Attribute providing a group description.
* **ldap_userdesc** (string, default: `"cn"`) - Attribute providing a human-readable user name.
* **ldap_useruid** (string, default: `"cn"`) - Attribute providing a username.
* **ldap_memberattr** (string, default: `"memberUid"`) - Attribute holding group members' IDs.
* **ldap_memberattr_format** (string, default: `"%u"`) - Simple LDAP expression for extracting a user ID.
* **ldap_memberattr_format_re** (string, default: `""`) - Allows extracting the user ID with a regular expression.

**Options (parameters):**

* **ldap_auth_check** (boolean, default: `true`) - Enables checking if a shared roster entry actually exists in the XMPP database.
* **ldap_user_cache_validity** (integer, default: top-level/300) - Specifies in seconds how long are the roster entries kept in the cache. 
* **ldap_group_cache_validity** (integer, default: top-level/300) - Specifies in seconds how long is the user's membership in a group kept in cache .
* **ldap_user_cache_size** (integer, default: top-level/1000) - Specifies how many shared roster items are kept in cache.
* **ldap_group_cache_size** (integer, default: top-level/1000) - Specifies how many roster group entries are kept in cache.

**Options (LDAP filters):**

* **ldap_rfilter** (string, default: top-level/`""`) - Used to find names of all shared roster groups.
* **ldap_gfilter** (string, default: top-level/`""`) - Used for retrieving the human-readable name and the members of a group.
* **ldap_ufilter** (string, default: top-level/`""`) - Used for retrieving the human-readable name of the roster entries.
* **ldap_filter** (string, default: top-level/`""`) - Filter AND-ed with previous filters.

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

### mod_carboncopy

Provides support for [XEP-0280 (Message Carbons)](http://xmpp.org/extensions/xep-0280.html). A very useful and widely used module in many famous chat services like facebook, yahoo messenger, skype etc. Helps a carbon enabled client to receive all normal chat messages and stay in sync with messages sent/received from/to other devices to help user switch devices without any confusions.

More information can be found [here](https://github.com/esl/MongooseIM/wiki/mod_carboncopy).

**No options for this module**