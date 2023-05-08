The JSON structure below represents the default configuration.

Configuration values wrapped in angle brackets (e.g. `"<string>"`) MUST be defined by the person running the application.

You are free to only define the options you want to override.

_Keep in mind that the comments are there for explanatory purposes and MUST NOT be included in your configuration. Failing to follow this requirement will result in the server failing to start up._

```js
{
    // Defines HTTP options that affect how the client-facing component of the
    // server behaves.
    "http_server": {
        // The hostname or IP address to bind.
        // "0.0.0.0" instructs the server to listen on all network interfaces.
        "host": "0.0.0.0",

        // The port used to accept incoming client requests.
        "port": 9000,

        // The minimum log level needed before logging activity.
        "log_level": "warn",

        // Defines options that affect various authentication schemes.
        "authentication": {
            // Defines options for the "Basic" authentication scheme.
            "basic": {
                // The amount of time before a user's "Basic" authentication
                // token expires.
                "timeout_in_seconds": 3600
            }
        },

        // Defines options that affect how client requests are handled.
        "requests": {
            // The number of threads dedicated to servicing client requests.
            // When adjusting this value, consider adjusting "background_io/threads"
            // and "irods_client/connection_pool/size" as well.
            "threads": 3,

            // The maximum size allowed for the body of a request.
            "max_rbuffer_size_in_bytes": 8388608,

            // The amount of time allowed to service a request. If the timeout
            // is exceeded, the client's connection is terminated immediately.
            "timeout_in_seconds": 30
        },

        // Defines options that affect tasks running in the background.
        // These options are primarily related to long-running tasks.
        "background_io": {
            // The number of threads dedicated to background I/O.
            "threads": 3
        }
    }

    // Defines iRODS connection information.
    "irods_client": {
        // The hostname or IP of the target iRODS server.
        "host": "<string>",

        // The port of the target iRODS server.
        "port": 1247,

        // The zone of the target iRODS server.
        "zone": "<zone>",

        // The credentials for the rodsadmin user that will act as a proxy
        // for all authenticated users.
        "proxy_rodsadmin": {
            "username": "<string>",
            "password": "<string>"
        },

        // Defines options for the connection pool.
        "connection_pool": {
            // The number of connections in the pool.
            "size": 6,

            // The amount of time that must pass before a connection is
            // renewed (i.e. replaced).
            "refresh_timeout_in_seconds": 600
        },

        // The buffer size used for read operations.
        // Clients are not allowed to read more bytes than this value in
        // one API call.
        "max_rbuffer_size_in_bytes": 8192,

        // The buffer size used for write operations.
        // Clients are not allowed to write more bytes than this value in
        // one API call.
        "max_wbuffer_size_in_bytes": 8192,

        // The number of rows that can be returned by a GenQuery or Specific
        // query. If the client specifies a number greater than the value
        // defined here, it will be clamped to this value. If the client does
        // not specify a value, it will be defaulted to this value.
        "max_number_of_rows_per_catalog_query": 15
    }
}
```