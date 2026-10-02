Configuration is done with the SmartDataJobs_config.properties file. To create at your servers configurtion root. (e.g. /opt/payara5/domains/domain1/config)

General configuration options:

|Parameter        |Description                                               |Default       |optional|
|-----------------|----------------------------------------------------------|--------------|--------|
|debugmode        |If true debug mode with extended server logging is active |false         |yes     |
|startup.smartdataurl_N|Smartdata URL for jobs resource number N             |-             |yes     |
|startup.collection_N  |Collection name for job resource numer N             |-             |yes     |
|startup.storage_N     |Storage name for job resource numer N                |-             |yes     |

Example configuration file: SmartDataJobs_config.properties:
```
debugmode=false
# Setting up table with job definitions that should run at serverstart
startup.smartdataurl_1=/SmartDataAirquality	# SmartData instance used for data access
startup.collection_1=datajobs			# collection containing job definitions
startup.storage_1=smartmonitoring		# Storage where the collection is stored
# Setting up email communication
smtp.server=smtp.hsbi.de
smtp.port=587
smtp.auth = true
smtp.username=yourname@yourdomain.net
smtp.password=yourpassword
```

## Startup configuration

Startup configuration configures Ressouces for jobs that should be called with startAll() to start all jobs that are recurring jobs.