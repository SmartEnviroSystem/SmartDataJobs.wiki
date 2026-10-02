Jobs in SmartDataJobs are configured trough database entries. All jobs are stored in a table thats name can be given with the call of the REST API. Default table name is "datajobs"

Example:
http://localhost:8080/SmartDataJobs/smartdatajobs/jobexecution/start?smartdataurl=/SmartDataTest&storage=smartmonitoring&collection=myjobs&id=2

JobConfigurations are stored in the databasetable with given to the api (e.g. datajobs)

|Parameter  |Description                                               |default value |optional|
|-----------|----------------------------------------------------------|--------------|--------|
|name       |Jobs name                                                 |-             |no      |
|desc       |Jobs description                                          |-             |no      |
|action     |Name of the action to execute. Without Action prefix      |-             |no      |
|active     |If true the job will be executed                          |-             |no      |
|start      |Date and time when to start at                            |-             |no      |
|stop       |Date and time when to stop execution                      |-             |yes     |
|repeatsecs |Intervall in seconds to call the Job.                     |-             |yes     |

The execution timepoint when useing repeating is calculated in intervall points from the given start date.