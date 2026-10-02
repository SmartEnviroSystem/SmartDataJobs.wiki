MailAction sends Emails when triggered.

## Configuration

This Action has two configuration. One stored in the database as useual for the job configurations and one stored at the SmartDataJobs configuration file in server. The last one stores mail send authentication data.

### Mail send authentication data (SmartDataJobs_config.properties)

|Parameter     |Description                                               |Default value |optional|
|--------------|----------------------------------------------------------|--------------|--------|
|smtp.server   |Mail servers address                                      |-             |no      |
|smtp.port     |Mail servers port                                         |-             |no      |
|smtp.auth     |Must set to "true" if mail sending needs authentication   |false         |yes     |
|smtp.user     |Username for sending mails                                |-             |yes     |
|smtp.password |Password for sending mails                                |-             |yes     |

### Mail configuration

MailAction defines the following job parameters asside the normal JobConfiguration:

|Parameter     |Description                                               |Default value |optional|
|--------------|----------------------------------------------------------|--------------|--------|
|sender        |Senders mail address                                      |-             |no      |
|reciver       |Recivers email adresses, separated by comata              |-             |no      |
|bbcs          |Blind copy reciver adresses, separated by comata          |-             |yes     |
|subject       |Mails subject                                             |-             |no      |
|content       |Mails text or html content                                |-             |no      |
|files         |List of files seperated by comata to attach at mail       |-             |yes     |