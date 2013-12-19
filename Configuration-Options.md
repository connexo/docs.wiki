## Configuration File

A sample configuration file is available [here](https://github.com/vip2phone/switch/blob/master/apps/switch/test/resources/test.config.example)

__cache_lifetime__: Default lifetime for cached items.

__mysql__:
  * __host__: Mysql hostname.
  * __port__: Mysql port.
  * __user__: Mysql username.
  * __pass__: Mysql password.
  * __db__: Mysql Database name.
  * __pool_size__: Mysql pool size.
  * __timeout__: Mysql timeout (actually, this is the timeout set on the gen_server:call's to switch_db).

## Configuration taken from mysql

**NOTE**: All configuration options taken from mysql **can be overrided** by using them in the server config file.

 * __max_call_len__: System maximum call length.
 * __max_dial_time__: System maximum dial time (a dialed call without being answered).
 * __average_call_len__: Average call length (used to estimate route costs and LCR).
 * __http_address__: HTTP server listen address.
 * __http_port__: HTTP server listen port.
 * __http_acceptors__: HTTP maximum number of concurrent connections.
 * __fastagi_address__: AGI server listen address.
 * __fastagi_port__: AGI server port address.
 * __fastagi_backlog__: AGI server maximum number of concurrent connections.
