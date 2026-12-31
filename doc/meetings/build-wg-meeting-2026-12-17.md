# Node.js Build WorkGroup Meeting 2026-12-17

## Time

**UTC Thu, Dec 17, 2026, 04:00 PM**:

| Timezone | Date/Time |
| -------- | --------- |
| US / Pacific | Thu, Dec 17, 2026, 08:00 AM |
| US / Mountain | Thu, Dec 17, 2026, 09:00 AM |
| US / Central | Thu, Dec 17, 2026, 10:00 AM |
| US / Eastern | Thu, Dec 17, 2026, 11:00 AM |
| EU / Western | Thu, Dec 17, 2026, 04:00 PM |
| EU / Central | Thu, Dec 17, 2026, 05:00 PM |
| EU / Eastern | Thu, Dec 17, 2026, 06:00 PM |
| Moscow | Thu, Dec 17, 2026, 07:00 PM |
| Chennai | Thu, Dec 17, 2026, 09:30 PM |
| Hangzhou | Fri, Dec 18, 2026, 12:00 AM |
| Tokyo | Fri, Dec 18, 2026, 01:00 AM |
| Sydney | Fri, Dec 18, 2026, 03:00 AM |

Or in your local time:

* https://www.timeanddate.com/worldclock/fixedtime.html?msg=Node.js+Foundation+Build%20WorkGroup+Meeting+2026-12-17&iso=20261217T160000
* or https://www.wolframalpha.com/input/?i=04%3A00%20PM+UTC%2C+Dec%2017%2C%202026+in+local+time

## Links

* **Recording**: <https://www.youtube.com/watch?v=9QWjvLtJSis>
* Minutes: <https://hackmd.io/@openjs-nodejs/B1LWSpOxXx>
* GitHub Issue: <https://github.com/nodejs/build/issues/4596>

## Present

* Richard Lau (@richardlau)
* Ryan Aslett (@ryanaslett)
* Stewart Addison (@sxa)
* ?

### Observers/Guests

_None._

## Agenda

### Announcements

_No announcements._

### Issues and Pull Requests

Extracted from **build-agenda** labelled issues and pull requests from the **nodejs org** prior to the meeting.

#### nodejs/build

* Request for Jenkins plugin Dark Theme [#4588](https://github.com/nodejs/build/issues/4588)
  * Concern over potential for themes to break on updates. Having it as a plugin is fraught with risk. Direction has been to remove rather than add plugins
* Removing Windows 10 and Windows Server 2016 machines from the CI. [#4561](https://github.com/nodejs/build/issues/4561) - Being decommissioned by end of the week
* Reallocate orka resources now that macos15-x64 is unsupported in v27? [#4540](https://github.com/nodejs/build/issues/4540) - Defer to new year. Not a good time of year to adjust orka config. Would involve asking macstadium to reprovision one of the x64 as an arm64 host
* Request for `openssl` on Alpine Linux [#4526](https://github.com/nodejs/build/issues/4526) - action item on sxa
* Rethink download metrics processing? [#4519](https://github.com/nodejs/build/issues/4519) - back to figuring out what we want to collect and go to LF on privacy issues. Identify the interested parties and try to move forward. Can be done in parallel with existing solution
  * Is gzemnid still required? [#4501](https://github.com/nodejs/build/issues/4501)
  * Deactivated so we should just turn it off. 
* Solidify Digital Ocean Partnership [#4499](https://github.com/nodejs/build/issues/4499)
  * Final contract setup in progress but we can reinstate capacity that we removed previously e.g. RHEL10
* Node.js 20 End-of-Life action items [#4306](https://github.com/nodejs/build/issues/4306)
  * Check for webhook on staging server - everything else should be done now. Probably still in place as it runs the nightly builds. Calls Jenkins API when changes are made.
* Disk full on Jenkins CI server [#3747](https://github.com/nodejs/build/issues/3747)
  * We should look at moving to using the "discard builds" option which is built into jenkins.
  * Possibly also enable compression by default instead of the current script that compresses them directly on the file system - sxa to investigate
  * Workspace issue can occur when multiple operations happen on the workspace machines in parallel. Disk space pressures there are from the matrix jobs. Solution may be the move to pipelines. But need to collate the implications of doing that.

#### nodejs/TSC

* Proposal: use Node.js sponsorship funds for additional CI/build capacity on Hetzner [#1903](https://github.com/nodejs/TSC/issues/1903)
  * Alpine release build system?
  * Would only want to use that if we've exhausted options elsewhere
  * Potential for more critical systems to be on Hetzner
  * No desire to use it for the sake of it - we need to have an identifiable problem which would be solved before taking advantage of this
  * "Bursty" problem should be solved with ephemeral servers
  * Motivation: We already have a relationship with them for the performance systems

## Q&A, Other

* IBM Cloud machines will need a migration to get them out of "Classic Infrastructure". Being worked on just now. Moving the workspace machine will need special consideration, particularly now that it is used for the binary_tmp repository
* OSU want to reboot the Linux/ppc64le machines - was initially going to be middle of the week but will now happen on Friday https://github.com/nodejs/build/issues/4598
* ssh/openssl PQC: Some distributions (Definitely RHEL8, Ubuntu 22, although 24 has an experimental repository) do not support the new algorithms which makes general enablement across the build/test systems impossible at the moment.
  * Focus on the critical servers (Jenkins, release build machines)
  * Threat picture changed from "one off attack" to "Flood of water finding a crack"
  * Has there been any activity in producing a CBOM for cryptography? cbom kit scans and finds the APIs (Ryan may run that over the codebase on his own machine)
  * Node has two crypto APIs (Legacy and web) which make it slightly confusing
* Ephemeral machines?
  * Lots of Azure credits that we can utilise as a prototype
  * Could we experiment with redis or valkey (Redis compatible protocol) back ends or sccache to cache rust?
  * github workflows are already using sccache (Unlike jenkins builds which use ccache)

## Upcoming Meetings

* **Calendar**: <https://nodejs.org/calendar>

Click `Add to Google Calendar` at the bottom left to add to your own Google calendar.
