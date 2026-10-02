This page describes the shutdown behavior of SmartDataJobs.

## General behaviour

When the application gets undeployed or the server shuts down with it's internal shutdown methods, a contextDestroyed() method will be called in an class that implements ServletContextListener.

**Note:** This is the same workflow in all Smart* Backend components, but not yet implemented in SmartDataPorter.