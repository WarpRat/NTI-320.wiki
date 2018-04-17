* How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?

>To get started I left my configuration files in the /etc/nagios directory. This was the simplest way to do it for a quick lab. The book recommends changing the nagios.cfg to point at a cfg directory instead of individual cfg files. This would allow an administrator to create folders for either individual monitoring targets, or different classes of monitoring targets (webserver, application server, database, etc.) If I were deploying nagios in a production environment I would use this method to keep the configuration directories clean and clearly labeled.

* Which file(s) control who gets paged or emailed if a service goes down?

>Nagios can only notify contact groups, which are defined by the contactgroups.cfg - contact groups are made up of individual contacts which are configured under contacts.cfg

* What is the name of the object file that places monitoring on your client machine?

>checkcommands.cfg

* What is NRPE?  What is it used for?

>NRPE = Nagios Remote Plugin Execution allows for executing Nagios plugins on remote machines witch allows monitoring of a large, distributed environment.

* What is a dependency?

> Something that other services rely on, in other words something that will cause collateral damage if it goes down.

* Why would you choose to configure a dependency in Nagios?

>To help pinpoint where problems in your environment are. If a core switch between your nagios server and a service that you want to monitor goes down, the service may not be down for everyone, and diverting resources from the switch that's out to a service that may not be down will lead to a longer overall recovery time.

* Make a quick diagram of dependencies in your network.

```________       _________     _______       ________       ___________  ```
```|       |     |        |    |       |     |        |     |           |```
```|Laptop | --> |Home WAP| -->|Router | --> |  ISP   | --> | AWS/Nagios|```
```|_______|     |________|    |_______|     |________|     |___________|```