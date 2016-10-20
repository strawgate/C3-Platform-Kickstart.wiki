## Overview

A common complaint of BigFix administrators is how long it takes for a device to initially check-in or start responding to new actions after installation.

In this guide we'll cover three ways to improve the speed your clients initialize and start reporting.

1. Easy CPU Usage Staggering
1. Using clientsettings.cfg
1. Granular CPU Usage Staggering

Before we begin -- a note about BESClient CPU Usage:

* The BigFix Agent is always limited to a single CPU Core
* A BigFix Agent on a quad core system set to use 40% CPU will use 40% of one CPU core for a maximum of 10% CPU on the system.

Don't be afraid to crank up the CPU usage during the initial device provisioning!

## Easy CPU Usage Staggering

The easiest method to improve client provisioning is to increasing the CPU Usage of your clients for the first couple of hours its installed.

We have provided a fixlet in C3 Platform Kickstart [here](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2025%25%20for%2012%20Hours%20then%202%25.bes).

#### Fixlet: "Config - Client Setting - CPU Usage - 25% for 12 Hours then 2%"
When actioned against an endpoint, sets the CPU Usage to 25% for 12 Hours and then drops the CPU back to 2% after that 12 hours. 

This will speed up your software installations, group memberships, etc once it has run

## Using clientsettings.cfg

If you include a file, "clientsettings.cfg" next to your client installer (.pkg, .exe) then when the installation runs it will use settings from that clientsettings.CFG file. We can increase our client CPU at installation by including a clientsettings.cfg file with the following contents:

_BESClient_Resource_StartupNormalSpeed=1

_BESClient_Resource_SleepIdle=375

_BESClient_Resource_WorkIdle=125


## Granular CPU Usage Staggering

This method can be used with the, "Using clientsettings.cfg" method. It requires the use of the various CPU Usage fixlets in the C3 Platform Kickstart site as well as the creation of a couple Computer Groups.

In this example we will set up three stages and set the CPU usage according to the stage.

### Stage One
Made of computers less than 1 hour old and we will set the CPU usage on those to 25%.

#### Content

> Computer Group: Client Age - Install to 1 Hour Old

> Computer Group Relevance: (it > now - 1*hour) of minimum of subscribe times of sites

> Fixlet: [Config - Client Setting - CPU Usage - 25%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2025%25.bes)

#### Action

> Action: Dynamically target the, "Client Age - Install to 1 Hour Old" group as a policy action.

### Stage Two
Made of computers more than 1 hour old but less than 1 day old and we will set the CPU usage on those to 10%.

#### Content

> Computer Group: Client Age - 1 Hour Old to 1 Day Old

> Computer Group Relevance: (it > now - 1 * Day and it < now - 1 * Hour) of minimum of subscribe times of sites

> Fixlet: [Config - Client Setting - CPU Usage - 10%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2010%25.bes)

#### Action

> Action: Dynamically target the, "Client Age - 1 Hour Old to 1 Day Old" group as a policy action.

### Stage Three
Made of computers more than 1 day old but less than 1 week old and we will set the CPU usage on those to 2% (Default).

#### Content

> Computer Group: Client Age - 1 Day Old to 1 Week Old

> Computer Group Relevance: (it > now - 1 * Week and it < now - 1 * Day) of minimum of subscribe times of sites

> Fixlet: [Config - Client Setting - CPU Usage - 2%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%202%25.bes)

#### Action

> Action: Dynamically target the, "Client Age - 1 Day Old to 1 Week Old" group as a policy action.

You can combine this with the ClientSettings.cfg to set the CPU Usage very high and then ramp it down as the client gets older and older.