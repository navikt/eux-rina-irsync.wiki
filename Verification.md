### Verification

What should happen is that IRSYNC sends a SYN00X request for the latest RINA IR content based on the currently installed version.

Then IRSYNC waits for the configured time, usually 10 minutes.

Iff the AP has a newer version, IRSYNC will receive a SYN00X response with the new version.
IRSYNC will then proceed to install that version.


## logs

# IRSYNC

```
2024-01-10 04:30:01  [scheduling-1] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.scheduledAutomaticUpdate 49 - running scheduled
2024-01-10 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.silentUpdate 57 - calling automaticUpdate() ...
2024-01-10 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 66 - starting actual automaticUpdate()
2024-01-10 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.orderNewInstitutionVersions 156 - institutions = [NO:889640782]
2024-01-10 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$orderNewInstitutionVersions$5 162 - ciVersions: NO:889640782:3.0.162422
2024-01-10 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$orderNewInstitutionVersions$6 167 - Requesting version [3.0.162422|as|3.0.162422] for CI [NO:889640782]
2024-01-10 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 68 - Waiting for 10 minutes for new versions to arrive in RINAs
2024-01-10 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 74 - Done waiting. Installing new versions.
2024-01-10 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$installNewInstitutionVersion$3 141 - CI: NO:889640782 Installing now... resource version: 3.0.162522-20240110T033634
2024-01-10 04:40:29  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 76 - Done installing.
2024-01-10 04:40:29  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaCpiSynchronizationService.getInstitutionVersions 101 -  UP TO DATE : NO:889640782 installedVersion 3.0.162522-20240110T033634 is >= available 3.0.162522-20240110T033634
```


1. SEND SYN00X
```
2024-01-10 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$orderNewInstitutionVersions$6 167 - Requesting version [3.0.162422|as|3.0.162422] for CI [NO:889640782]
```
2. WAIT 10 MINUTES
```
2024-01-10 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 68 - Waiting for 10 minutes for new versions to arrive in RINAs
2024-01-10 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 74 - Done waiting. Installing new versions.
```
The `Installing new versions.` part is optimistic, it is not known if there are any new versions yet.
3. INSTALL NEW VERSION
```
2024-01-10 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$installNewInstitutionVersion$3 141 - CI: NO:889640782 Installing now... resource version: 3.0.162522-20240110T033634
2024-01-10 04:40:29  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 76 - Done installing.
```
Iff there is a new version, it will be installed. If not, the log will say `No new versions found.`

Finally, the log indicates whether the installation was successful or not, and which version is currently installed.
```
2024-01-10 04:40:29  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaCpiSynchronizationService.getInstitutionVersions 101 -  UP TO DATE : NO:889640782 installedVersion 3.0.162522-20240110T033634 is >= available 3.0.162522-20240110T033634
```
This is a new version `3.0.162522`, compared to the one installed before the update `3.0.162422`.


## No new version available

In the rare event that no new RINA IR is available, the log will *not* show the line `Installing now.`, but immediately `Done installing.` and the `UP TO DATE` line will show the same version installed `3.0.161711`.
The suffix `-20240110T033634` is the timestamp of the version that was downloaded and does not indicate a new version, just the date and time it was downloaded.
```
2023-12-26 04:30:01  [scheduling-1] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.scheduledAutomaticUpdate 49 - running scheduled
2023-12-26 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.silentUpdate 57 - calling automaticUpdate() ...
2023-12-26 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 66 - starting actual automaticUpdate()
2023-12-26 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.orderNewInstitutionVersions 156 - institutions = [NO:889640782]
2023-12-26 04:30:01  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$orderNewInstitutionVersions$5 162 - ciVersions: NO:889640782:3.0.161711
2023-12-26 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.lambda$orderNewInstitutionVersions$6 167 - Requesting version [3.0.161711|as|3.0.161711] for CI [NO:889640782]
2023-12-26 04:30:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 68 - Waiting for 10 minutes for new versions to arrive in RINAs
2023-12-26 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 74 - Done waiting. Installing new versions.
2023-12-26 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaAutomaticUpdatesController.automaticUpdate 76 - Done installing.
2023-12-26 04:40:02  [qtp1810518740-20] INFO  n.n.e.r.a.r.RinaCpiSynchronizationService.getInstitutionVersions 101 -  UP TO DATE : NO:889640782 installedVersion 3.0.161711-20231224T033621 is >= available 3.0.161711-20231225T033643
```

# Holodeck

TBD

<pre>
```mermaid
graph TD;
  A-->B;
  A-->C;
  B-->D;
  C-->D;
```
</pre>
