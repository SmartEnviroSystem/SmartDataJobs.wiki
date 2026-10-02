The CheckNetAction allows to test connections over HTTP or FTP protocoll.

# Configuration

This Action has the following configuration parameters that should be stored in the datajobs_params table:

|Parameter        |Bedeutung                                                 |Standard      |optional|
|-----------------|----------------------------------------------------------|--------------|--------|
|url              |http:// or ftp:// url that should be checked              |-             |nein    |
|statuscode       |Expected HTTP status code. Checked on http(s) connections.|-             |ja      |
|requestmethod    |HTTP Request method to use for the check.                 |-             |ja      |
|username         |Username for the connection.                              |-             |ja      |
|userpwd          |Users password for the connection.                        |-             |ja  |
|checklastseconds |On FTP check time in seconds where a new file should be created on the target. |- |ja  |
