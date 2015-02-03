# Complete list

 * [Authentication](#Authentication)
 * [/version](#api_version)
 * [/simulate](#api_simulate)
 * [/cache](#api_cache)
 * [/fsapi](#api_fs)
 * [/fsapi/reload/:organization_id](#api_fs_reload)

----
# <a name="Authentication"></a>Authentication

[Basic HTTP Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) is supported. To use it, you have to acquire an API key from the backend or frontend interfaces. Then, for each HTTP request sent to the API, include a header like the following:

```
Authorization: Basic AUTHSTRING
```

Where **AUTHSTRING** is a base64 of a string composed like this:
```
key:secret
```

Trying it with curl: Use the **-uKEY:SECRET** switch, like:
```
$ curl -vXGET https://api.connexo.net/subscriber/list -u4084451d8994f7cb1cafa39eebaae1ea:80013271e873343a6bff7893508e6c700
```
----

# <a name="api_version"></a>/version

## Methods
 * GET

## Returns
 * 200

## Description
Returns the version number of the server. 

## Example
    $ curl -k https://localhost:8085/version

```json
{
  "version": "1.100"
}
```

----

# <a name="api_simulate"></a>/simulate

## Methods
 * GET

## Returns
 * 200

## Required Arguments

 * __ani__: **E164** number. **MUST** be an existant DID in the system.
 * __dnis__: Dialed number, as that particular subscriber would dial (i.e: probably *not* in E164).
 * __length__: Duration in seconds for the simulated call.
 * __trunk__: Trunk ID.

## Description
Simulates a call, returning an array of json calls (1 per route found to terminate the call, see [[Call Json Format]]).

## Example
    $ curl -k "https://localhost:8085/simulate? \
           "ani=12035551234 \
           "&dnis=00154115551122 \
           "&length=15"

----

# <a name="api_cache"></a>/cache/[:cache_name]/[:command]

## Methods
 * POST

## Returns
 * 204: The operation was successful.
 * 400: When an unknown command or bad parameters are given
 * 404: When an unknown cache is given

## Description
Manages the switch cache.

**:cache_name** can also be **all**, to execute the command in all the caches.

### Available commands
 * flush

## Example
    $ curl -X POST -k https://localhost:8085/cache/all/flush

----

# <a name="api_fs"></a>/fsapi

## Methods
 * POST

## Returns
 * 200 
 * 404

## Description
Used by FreeSwitch. No need to use this from your application.

----
# <a name="api_fs_reload"></a>/fsapi/reload/:organization_id

## Methods
 * POST

## Returns
 * 200 
 * 500

## Description
Will issue to freeswitch:
 * reloadxml
 * reloadacl
 * sofia profile <profile_name> rescan

