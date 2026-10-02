This page describes the startup behaviour of SmartDataJobs.

## General behaviour

When SmartDataJobs is deployed (either manual or trough a payara reboot) it does:
1. Searches for a SmartDataJobs_config.properties file in domain configuration directory.
2. Loads the configuration
3. When there is a startup configured all jobs from the configured source are loaded and prepared

### Startup behaviour for jobs with "start" and "repetesecs"

Every job that is configured with "start" and "repeatsecs" is setup to run on the next timeslot it would run if it was started at the start timepoint and repeated since then.

