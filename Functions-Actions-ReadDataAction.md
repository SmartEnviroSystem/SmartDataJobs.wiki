The ReadDataAction can read data from URLs. It supports reading of JSON Data but can deliver other data formats too.

# Configuration

This Action has the following configuration parameters that should be stored in the datajobs_params table:

|Parameter        |Description                                               |Standard      |optional|
|-----------------|----------------------------------------------------------|--------------|--------|
|url              |http url where data can be fetched                        |-             |no      |
|requestmethod    |HTTP Request method to use for the request                |GET           |yes     |
|username         |Username for the connection.                              |-             |yes     |
|userpwd          |Users password for the connection.                        |-             |yes     |
|urlparams        |JSON with parameters to send as path parameters           |-             |yes     |
|body             |Data to send along with an POST/PUT request.              |-             |yes     |
|prejobfield      |Name of the field from previous job result to send along  |-             |yes     |

**Example for urlparams:**
```
{
   "storage": "smartmonitoring",
   "filter": "synced,eq,false"
}
```
