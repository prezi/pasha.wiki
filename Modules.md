Pasha is designed to be modular and extensible. It has a main module with minimal functionality and modules to extend it.

## Main Module

The main module of pasha is capable of creating and managing Prio1 situations: you can start, confirm and stop Prio1s and assign Prio1 leader and communications role to people.

### Commands

Initiate a Prio1 situation (works only if there is no Prio1 currently going on):
```
pasha prio1 start <problem>
e.g. pasha prio1 start There is a network outage between Rackspace and EC2
```
Confirm a Prio1 (works only if there is a started Prio1):
```
pasha prio1 confirm
```
Stop a Prio1 (works only if there is a Prio1 going on):
```
pasha prio1 stop
```
Assign Prio1 leader role to a person (works only if there is a Prio1 going on):
```
pasha role leader <name>
e.g. pasha role leader elvis
```
Assign Prio1 communications role to a person (works only if there is a Prio1 going on):
```
pasha role comm <name>
e.g. pasha role comm elvis
```
Get info about a person:
```
pasha whois <name>
e.g. pasha whois elvis
```
## Changelog Module

This module makes Pasha capable of sending events to Changelog and query it for recent events.

### Commands

Query Changelog for recent changes:
```
pasha changelog <int>[smhd]
e.g. pasha changelog 25m
```
Send events to Changelog:
```
pasha changelog add <event>
e.g. pasha changelog add Elvis restarted HAProxy on lb5
```

## Pagerduty Module

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

### Commands

Trigger event:
```
pasha alert trigger  <service_name> <alert_description>:
e.g. pasha alert trigger Test_event now
```
List current events from Pagerduty :
```
pasha alert list

```