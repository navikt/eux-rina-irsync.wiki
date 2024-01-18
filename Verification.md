### Verification

The CSN usually publishes a new version of the RINA IR every day at 02:30 CE(S)T to all APs. 
It takes some minutes for the AP to ingest the new content.

Occasionally there are no changes in IR and CSN does not publish a new version. In that case, the AP will not have a new version to offer to NAs. 

At the scheduled time, usually 04:30 CE(S)T, IRSYNC sends a SYN002 request for the latest RINA IR content based on the currently installed version.

Then IRSYNC waits for the configured time, usually 10 minutes.

Iff the AP has a newer version, IRSYNC will receive a SYN001 response with the new version. IRSYNC will then proceed to install that version.

## logs

You can verify the operation of the IRSYNC app yourself by checking the logs at `D:\EESSI\IRSYNC\logs\eux-rina-irsync.log`. Your path will be different, depending on your IRSYNC installation.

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

Detailed explanation:

1. SEND SYN002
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

### SYN001 Up to and including CDM 4.2

Whenever RINA requests an IR update sending a SYN002 to the AP, the AP responds with a SYN001 containing the latest version of the IR if it is newer than the one stated in the SYN002 request.

1. Holodeck stores the XML SYN001 in `/eessi/share/repository/temp/plcin/` or whereever you set `TempDir` in holodeckb2b.conf.
2. Holodeck's file delivery module then stores the entire ebMS message including the XML SYN001 in `/eessi/share/data/msg_in/<CC>_<CI ID>/`
3. APclient then processes the MMD and stores its idea of a SED, i.e. the XML SYN001 without the SBDH, also in `/eessi/share/data/msg_in/<CC>_<CI ID>/`
4. APclient or CPITX then converts the XML SYN001 to RINAs JSON format and stores it in `/eess/share/cdm/organisation/`

In ACC, steps 1 to 3 store over 30 MB each. Step 4 stores about 20 MB as well. The total is about 100 MB per IR update. This data is never used again.
Provided the IR is updated daily, this amounts to about 3 GB per month, or 36 GB per year.

Only Holodeck cleans up its temporary files. The other components do not.

From `workers.xml` :

```xml
    <!-- ==============================================================
    This worker is responsible for cleaning up information on old and
    processed messages, i.e. remove the meta-data information from the
    database and delete associated payloads from the file system.
    Through the optional "purgeAfterDays" parameter the number of days
    after which the message information should be removed can be set.
    If not specified 30 days is used as the default setting.
    =============================================================== -->
    <worker name="cleanupWorker" interval="3600" activate="true" delay="60"
        workerClass="org.holodeckb2b.ebms3.workers.PurgeOldMessagesWorker">
        <!-- Using this configuration Pull Requests and "Empty MPC" Error Messages are removed after 1 day and the remaining message units after 7 days -->
        <parameter name="purgeAfterDays">7</parameter>
        <parameter name="purgePullDataAfter">1</parameter>
    </worker>

```


In PROD, the numbers are about 1/3 times higher.

We are working on a solution to delete this data after a few days.

# HolodeckB2B

Holodeck is the component that sends the SYN002 request to the APs. Some seconds after the IRSYNC app has requested the new version, Holodeck will send an ebMS User Message to the APs.

Examining the Holodeck log is usually only necessary when suspecting some problem with the IRSYNC app, e.g., no new IR SYNC received on two consequetive days.

The log at `D:\EESSI\HolodeckB2B\logs\holodeckb2b.log` will show something like this:

```
2024-01-10 04:30:48,534 (pool-2-thread-1)[INFO ] org.holodeckb2b.ebms3.submit.core.MessageSubmitter - User Message succesfully submitted
2024-01-10 04:30:50,489 (pool-2-thread-5)[INFO ] org.holodeckb2b.msgproc.INITIATOR_OUT_FLOW.AddPayloads - Payload content located at 'D:\EESSI\Share\repository\temp\plcout\e02b869e-ecb5-43a9-ada7-12cdd49197b2.xml' added to message
2024-01-10 04:30:50,504 (pool-2-thread-5)[INFO ] org.holodeckb2b.events.SyncEventProcessor - A SignatureCreatedEvent event [EV-cd6647d9-7dc4-43d5-858b-22577a78a46a] was raised for UserMessage with msgId=4c54419d-0b99-4f58-9cdd-b535052e8379@10.184.224.47
2024-01-10 04:30:50,504 (pool-2-thread-5)[INFO ] org.holodeckb2b.msgproc.INITIATOR_OUT_FLOW.RaiseSignatureCreatedEvent - Raised SignatureCreatedEvent [id=EV-cd6647d9-7dc4-43d5-858b-22577a78a46a] for UserMessage with msgId=4c54419d-0b99-4f58-9cdd-b535052e8379@10.184.224.47
2024-01-10 04:30:50,551 (pool-2-thread-5)[INFO ] org.holodeckb2b.msgproc.INITIATOR_OUT_FLOW.CheckSentResult - UserMessage with msg-id [4c54419d-0b99-4f58-9cdd-b535052e8379@10.184.224.47] is being sent
2024-01-10 04:30:51,239 (pool-2-thread-5)[INFO ] org.holodeckb2b.msgproc.INITIATOR_IN_FLOW.ReadReceipt - Receipt [msgId=4cd9e8fd-8a2a-4cf7-8ff0-a35470a436e1@NO:APNO01] received for message with id:4c54419d-0b99-4f58-9cdd-b535052e8379@10.184.224.47
```

The outbound SYN002 user message XML payload is stored at `D:\EESSI\Share\msg_out\e02b869e-ecb5-43a9-ada7-12cdd49197b2.xml` and looks like this:

```xml
<sbdh:StandardBusinessDocument xmlns:sbdh="http://eessi.dgempl.ec.europa.eu/namespaces/sbdh" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://eessi.dgempl.ec.europa.eu/namespaces/sbdh SYNC_SUC_02-4.2-DataDestination-DataSource-Start-SYN002-4.2.xsd">
    <sbdh:StandardBusinessDocumentHeader>
        <sbdh:HeaderVersion>1.1</sbdh:HeaderVersion>
        <sbdh:Sender>
            <sbdh:Identifier Authority="urn:eu:europa:ec:dgempl:eessi:ir">NO:889640782</sbdh:Identifier>
            <sbdh:ContactTypeIdentifier>DataDestination</sbdh:ContactTypeIdentifier>
        </sbdh:Sender>
        <sbdh:Receiver>
            <sbdh:Identifier Authority="urn:eu:europa:ec:dgempl:eessi:ir">NO:APNO01</sbdh:Identifier>
            <sbdh:ContactTypeIdentifier>DataSource</sbdh:ContactTypeIdentifier>
        </sbdh:Receiver>
        <sbdh:DocumentIdentification>
            <sbdh:TypeVersion>4.2</sbdh:TypeVersion>
            <sbdh:InstanceIdentifier>e6f10641-175c-402f-bfa9-5bf628ddd517</sbdh:InstanceIdentifier>
            <sbdh:Type>SYN002</sbdh:Type>
            <sbdh:CaseAction>Start</sbdh:CaseAction>
            <sbdh:CreationDateAndTime>2024-01-10T04:30:02.109+01:00</sbdh:CreationDateAndTime>
        </sbdh:DocumentIdentification>
        <sbdh:BusinessScope>
            <sbdh:CaseId>
                <sbdh:InstanceIdentifier>ed8068b1-ed1c-4cda-8b56-cd8ad4c5082a</sbdh:InstanceIdentifier>
                <sbdh:BusinessServiceName>SYNC_SUC_02:4.2</sbdh:BusinessServiceName>
            </sbdh:CaseId>
            <sbdh:SetId>e02b869e-ecb5-43a9-ada7-12cdd49197b2</sbdh:SetId>
            <sbdh:DocumentVersion>1</sbdh:DocumentVersion>
            <sbdh:PersonalProtectedCase>false</sbdh:PersonalProtectedCase>
        </sbdh:BusinessScope>
    </sbdh:StandardBusinessDocumentHeader>
    <sedSYN002:SYN002 xmlns:sedSYN002="http://ec.europa.eu/eessi/ns/4_2/SYN002" sedGVer="4" sedPackage="SystemComponents/SystemContext/SYN002" sedVer="2">
  <RequestForIRSync>
    <currentVersion>3.0.162422</currentVersion>
  </RequestForIRSync>
</sedSYN002:SYN002>
</sbdh:StandardBusinessDocument>
```

The AP needs some time to prepare and send the SYN001 response. After some minutes the log will show that the SYN003 from APNO01 was received. :

```
2024-01-10 04:36:19,750 (pool-3-thread-1)[INFO ] org.holodeckb2b.msgproc.INITIATOR_OUT_FLOW.CheckSentResult - PullRequest with msg-id [765b8cb4-3719-46ef-9396-bb2a03e45723@NO:889640782] is being sent
2024-01-10 04:36:20,360 (pool-3-thread-2)[WARN ] org.holodeckb2b.msgproc.INITIATOR_IN_FLOW.StartProcessingUsrMessage - User message [msgId= 65984bb8-7fac-4ad5-b6b5-8f2a9c429bc8@NO:APNO01] is ready for processing
2024-01-10 04:36:20,750 (pool-3-thread-2)[INFO ] org.holodeckb2b.deliverymethod.file.AbstractFileDeliverer - User message with msgID=65984bb8-7fac-4ad5-b6b5-8f2a9c429bc8@NO:APNO01 successfully delivered
2024-01-10 04:36:20,750 (pool-3-thread-2)[INFO ] org.holodeckb2b.msgproc.INITIATOR_IN_FLOW.DeliverUserMessage - Successfully delivered user message [msgId=65984bb8-7fac-4ad5-b6b5-8f2a9c429bc8@NO:APNO01]
2024-01-10 04:36:20,797 (pool-3-thread-2)[INFO ] org.holodeckb2b.events.SyncEventProcessor - A ReceiptCreatedEvent event [EV-3c2d2f4b-ba6a-4faa-b875-277e8146ff41] was raised for UserMessage with msgId=65984bb8-7fac-4ad5-b6b5-8f2a9c429bc8@NO:APNO01
2024-01-10 04:36:23,016 (pool-2-thread-3)[INFO ] org.holodeckb2b.msgproc.INITIATOR_OUT_FLOW.CheckSentResult - Receipt with msg-id [73e1b703-0b70-44db-905a-8a49d3f903d9@NO:889640782] is being sent
```

The SYN001 response is stored at `D:\EESSI\Share\msg_in\NO_889640782\65984bb8-7fac-4ad5-b6b5-8f2a9c429bc8.xml` and starts like this:

```xml
<sbdh:StandardBusinessDocument xsi:schemaLocation="http://eessi.dgempl.ec.europa.eu/namespaces/sbdh SYNC_SUC_02-4.2-DataSource-DataDestination-New-SYN001-4.2.xsd" xmlns:sbdh="http://eessi.dgempl.ec.europa.eu/namespaces/sbdh" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:sed="http://ec.europa.eu/eessi/ns/4_2/SYN001">
    <sbdh:StandardBusinessDocumentHeader>
        <sbdh:HeaderVersion>1.1</sbdh:HeaderVersion>
        <sbdh:Sender>
            <sbdh:Identifier Authority="urn:eu:europa:ec:dgempl:eessi:ir">NO:APNO01</sbdh:Identifier>
            <sbdh:ContactTypeIdentifier>DataSource</sbdh:ContactTypeIdentifier>
        </sbdh:Sender>
        <sbdh:Receiver>
            <sbdh:Identifier Authority="urn:eu:europa:ec:dgempl:eessi:ir">NO:889640782</sbdh:Identifier>
            <sbdh:ContactTypeIdentifier>DataDestination</sbdh:ContactTypeIdentifier>
        </sbdh:Receiver>
        <sbdh:DocumentIdentification>
            <sbdh:TypeVersion>4.2</sbdh:TypeVersion>
            <sbdh:InstanceIdentifier>8a52eddb-7a67-481b-aa50-9d5939b8bb33</sbdh:InstanceIdentifier>
            <sbdh:Type>SYN001</sbdh:Type>
            <sbdh:CaseAction>New</sbdh:CaseAction>
            <sbdh:CreationDateAndTime>2024-01-10T03:36:07Z</sbdh:CreationDateAndTime>
        </sbdh:DocumentIdentification><sbdh:BusinessScope>
        <sbdh:SetId>8a52eddb-7a67-481b-aa50-9d5939b8bb33</sbdh:SetId>
        <sbdh:CaseId>
            <sbdh:InstanceIdentifier>ed8068b1-ed1c-4cda-8b56-cd8ad4c5082a</sbdh:InstanceIdentifier>
            <sbdh:BusinessServiceName>SYNC_SUC_02:4.2</sbdh:BusinessServiceName>
        </sbdh:CaseId><sbdh:DocumentVersion>1</sbdh:DocumentVersion>
    </sbdh:BusinessScope>
    </sbdh:StandardBusinessDocumentHeader>
    <sed:SYN001 xsi:schemaLocation="http://ec.europa.eu/eessi/ns/4_2/SYN001 SYN001-4.2.xsd">
        <IRSync>
            <version>3.0.162522</version>
            <InstitutionRepository>
                <CentralServicesNode>
                    <officialID>EU:CSN01</officialID>
                    <EbMSSignatureCertificates>
                        <EbMSSignatureCertificate>
                            <CertificateIdentification>
                                <thumbprint>C41245CBFAA5B3EA305A1DB4137F9A3B9E0E404A</thumbprint>
                            </CertificateIdentification>
                        </EbMSSignatureCertificate>
                    </EbMSSignatureCertificates>
                    <SystemMessageEndpoint>
                        <channel>https://csn1.eessi.testa.eu/msh/msh.mshHttpSoap12Endpoint/</channel>
                        <messageExchangePattern>push</messageExchangePattern>
                    </SystemMessageEndpoint>
                    <TLSCertificates>
                        <TLSCertificate>
                            <CertificateIdentification>
                                <thumbprint>B4FAE471139FF05FBA8683169A337B805CC72D19</thumbprint>
                            </CertificateIdentification>
                        </TLSCertificate>
                    </TLSCertificates>
                </CentralServicesNode>
                <Institutions>
                    <Institution>
                        <officialID>AT:4F00</officialID>
                        <cLDId>KFWELS</cLDId>
                        <countryCode>
                            <value>AT</value>
                        </countryCode>
                        <isPublicIndicator>
                            <value>1</value>
                        </isPublicIndicator>
                        <isLiaisonBodyIndicator>
                            <value>0</value>
...
```

`D:\EESSI\Share\msg_in\NO_889640782\` is the path for NAV, at your site it will be different. Your suffix will be `{COUNTRY_CODE}_{INSTITUTION_ID}` instead of `NO_889640782`.

