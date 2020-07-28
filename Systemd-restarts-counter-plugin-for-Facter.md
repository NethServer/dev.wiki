

Collecting the count of automatic service restarts caused by daemon crashes and other critical conditions can help to determine the severity of a bug, how widespread is it.

This is the proposal of a plugin for Facter that collects the count of daemon crashes (events).

# Analysis

The events count can be extrapolated from `/var/log/messages` and its archives.

The information we need to find, store and send to the inventory are

a) how many times an event occurred in the logs

b) if a change in the counter occurred since a previous check and when. This is necessary to intercept a trend.

About point B the change can be actually

1) No change at all. The counter is still the same.
2) **The counter was increased**, because at least one new event occurred. This is the notable event that should lead to an action.
3) The counter decreased, because a log archive was expunged.

The case 3 could temporarily "hide" 1 and 2 with a false result, but there are ways to mitigate this issue. Furthermore in the typical logrotate configuration (52 weekly logs covering 1 year of backlog) a log expunge is likely to not hide relevant present events.

# Implementation proposal

1. every day a cronjob analyses `/var/log/messages` and its archives, counting the occurrences of systemd lines causing an automatic
   restart of a service. This is an example:

       # zgrep -F  ', status=' /var/log/messages* 
       /var/log/messages-20200524.gz:May 21 03:22:27 nethservice systemd: netdata.service: main process exited, code=killed, status=6/ABRT

   The command above takes **less than one second to run** on a cheap server with one year of zipped log archives.
 
2. the cronjob opens a state file (see below) and compares the new counters with the previous ones

3. if at least one counter results increased the `changed` attribute is set with the current timestamp. `deltas` is updated accordingly, and the state file is overwritten with the new information. See the state file structure below

4. a simple Facter plugin reads the file contents and adds them to the system facts. 


## State file structure

This is the file written at 1595347246 seconds since the Unix Epoch. That instant the cronjob found an increment of 1 of netdata.service ABRT counter. Also we can see that in the past (at 1594936800) the asterisk.service KILL counter was increased of 2.

```json
{
    "changed": 1595347246,
    "counters": {
        "netdata.service@6/ABRT": {
            "count": 10,
            "delta": 1,
            "changed": 1595347246
        },
        "asterisk.service@9/KILL": {
            "count": 3,
            "delta": 2,
            "changed": 1594936800
        }
    }
}
```



## Fact search

As the Facter plugins actually sends the above data, the `changed` attribute represents a simple way to find those installations that generally have new events in the last day. Individual `delta` values can be the key to find specific problems for given services.

