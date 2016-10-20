## Overview

A common complaint of BigFix administrators is how long it takes for a device to initially check-in or start responding to new actions after installation.
In this guide we'll cover three ways to improve the speed your clients initialize and start reporting.

1. Easy CPU Usage Staggering
1. Using clientsettings.cfg
1. Granular CPU Usage Staggering

Before we begin -- a note about BESClient CPU Usage. The BigFix Agent is always limited to a single CPU Core and thus when we talk about percentages of CPU we are talking about percentages of a single CPU core. On a quad core system setting the BigFix Agent to use 40% CPU will result in the BigFix Agent using a maximum of 10% CPU on the system. Don't be afraid to crank up the CPU usage during the initial device provisioning!


## Easy CPU Usage Staggering

The easiest way to get started improving client provisioning is to increasing the CPU Usage of your clients for the first couple of hours after they are installed and then back off the CPU Usage after that.

We have provided a fixlet in C3 Power Management [here](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2025%25%20for%2012%20Hours%20then%202%25.bes).

This Fixlet, "Config - Client Setting - CPU Usage - 25% for 12 Hours then 2%" does what it implies -- when actioned against an endpoint it sets the CPU Usage to 25% for 12 Hours and then drops the CPU back to 2% after that 12 hours. If you Dynamically Target against your endpoints (preferably as a master operator) then when new machines come online they will increase their CPU usage automatically.

This will speed up your software installations, group memberships, etc after this action hits. That being said, it won't improve anything until the client sees the action. The next part covers how to improve the performance starting at client installation.


## Using clientsettings.cfg

If you include a file, "clientsettings.cfg" next to your client installer (.pkg, .exe) then when the installation runs it will use settings from that clientsettings.CFG file. If we want to increase our client CPU at installation we just need to include a clientsettings.cfg file with the following contents:

_BESClient_Resource_StartupNormalSpeed=1

_BESClient_Resource_SleepIdle=375

_BESClient_Resource_WorkIdle=125


## Granular CPU Usage Staggering

This method can be used with the, "Using clientsettings.cfg" method. It requires the use of the various CPU Usage fixlets in the C3 Platform Kickstart site as well as the creation of a couple Computer Groups.

In this example we will set up three stages and set the CPU usage according to the stage.

The first stage will be made of computers less than 1 hour old and we will set the CPU usage on those to 25%.
The second stage will be made of computers more than 1 hour old but less than 1 day old and we will set the CPU usage on those to 10%.
The thid stage will be made of computers more than 1 day old but less than 1 week old and we will set the CPU usage on those to 2% (Default).

First step is to create three computer groups:

Name: Client Age - Install to 1 Hour Old
Relevance: (it > now - 1*hour) of minimum of subscribe times of sites

Name: Client Age - 1 Hour Old to 1 Day Old
Relevance: (it > now - 1 * Day and it < now - 1 * Hour) of minimum of subscribe times of sites

Name: Client Age - 1 Day Old to 1 Week Old
Relevance: (it > now - 1 * Week and it < now - 1 * Day) of minimum of subscribe times of sites

Now you can use the CPU Usage Fixlets:

#### Fixlet: [Config - Client Setting - CPU Usage - 25%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2025%25.bes)

Dynamically target the, "Client Age - Install to 1 Hour Old" group as a policy action.

#### Fixlet: [Config - Client Setting - CPU Usage - 10%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%2010%25.bes)

Dynamically target the, "Client Age - 1 Hour Old to 1 Day Old" group as a policy action.

#### Fixlet: [Config - Client Setting - CPU Usage - 2%](https://github.com/strawgate/C3-Platform-Kickstart/blob/master/Fixlets/Config%20-%20Client%20Setting%20-%20CPU%20Usage%20-%202%25.bes)

Dynamically target the, "Client Age - 1 Day Old to 1 Week Old" group as a policy action.

You can combine this with the ClientSettings.cfg to set the CPU Usage very high and then ramp it down as the client gets older and older.