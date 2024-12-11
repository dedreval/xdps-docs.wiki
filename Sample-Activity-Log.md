
![image](https://github.com/user-attachments/assets/4e2667ad-53c6-4dc2-a7c8-5f055258c29f)

  | ds | DB | clsysrev202412_ds_20241211174806#d1065a75-937c-4e48-a83d-83b19c00d6e6.tar.gz | Sending successful |   |  
-- | -- | -- | -- | -- | -- | --
  | aries | FLOW | CD011044.pub3 | Sent to DS | 1 [46] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   2024-12-
  | aries | FLOW | CD011044.pub3 | Sent to DS | 1 [46] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   2024-12-11T17:47:11.754Z   clsysrev202412_ds_20241211174806#d1065a75-937c-4e48-a83d-83b19c00d6e6.tar.gz
  | system | PROCESS | PackageUpload | Process completed |   | process id=6, SUCCESSFUL
  | system | FILE | clsysrev_2024_12__aut_update_wml3g_1733939290836.zip | Start publishing |   |  
  | system | FILE | clsysrev_2024_12__aut_update_wml3g_1733939290836.zip | Loading completed |   | loaded successfully
  | system | PROCESS | Wml3gUpdate | Process completed |   | process id=8, SUCCESSFUL
  | system | PROCESS | Wml3gUpdate | Process started |   | process id=8, STARTED
  | system | PROCESS | PackageUnpack | Process completed |   | process id=7, SUCCESSFUL
  | system | FILE | clsysrev_2024_12__aut_update_wml3g_1733939290836.zip | Records created |   | 1
  | system | FILE | clsysrev_2024_12__aut_update_wml3g_1733939290836.zip | Package unzipped |   |  
  | system | PROCESS | PackageUnpack | Process started |   | process id=7, STARTED
  | system | PROCESS | PackageUpload | Process started |   | process id=6, STARTED
  | system | FILE | clsysrev_2024_12__aut_update_wml3g_1733939290836.zip | New package received |   |  
  | Cochrane SFTP | FLOW | CD011044.pub3 | Notified on Published | 1 [34] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   2024-12-11T17:47:11.754Z
  | aries | FLOW | CD011044.pub3 | Published in HW | 1 [33] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   2024-12-11T17:47:11.754Z   2024-12-11T17:47:11.754Z   clsysrev202412_semantico_20241211174604.tar.gz
  | system | FLOW | CD011044 | Content online |   | ContentOnline{deliveryId='clsysrev202412_semantico_20241211174604.tar.gz',   rawData=', transactionId='', sourceSystem='COCHRANE_LIBRARY',   eventType='CONTENT_ONLINE', doi='10.1002/14651858.CD011044.pub3',   endedAtTime='2024-12-11T17:47:11.754Z', messages='[]',   deliveryId='clsysrev202412_semantico_20241211174604.tar.gz',   workflowEventGroup='[WorkflowEventGroup{workflowEventType='publishedOnlineFinalForm',   workflowEventValue='2024-12-11T17:47:11.754Z'},   WorkflowEventGroup{workflowEventType='publishedOnlineCitationIssue',   workflowEventValue='2024-12-11T17:47:11.754Z'},   WorkflowEventGroup{workflowEventType='firstOnline',   workflowEventValue='2024-12-11T17:47:11.754Z'}]', firstPublishedOnline=true,   fullGroup=false, hasPart='[]'}', pubDates={firstOnline=2024-12-11T17:47:11.754Z,   publishedOnlineFinalForm=2024-12-11T17:47:11.754Z,   publishedOnlineCitationIssue=2024-12-11T17:47:11.754Z},   originalTime='2024-12-11T17:47:11.754Z', firstPublishedOnline=true,   bt=clsysrev.CDSR, recordName='CD011044', recordNumber=200011044, pubNumber=3,   eventName='CONTENT_ONLINE', eventDate=Wed Dec 11 17:47:11 UTC 2024,   dest=SEMANTICO}
  | semantico | DB | clsysrev202412_semantico_20241211174604.tar.gz | Sending successful |   |  
  | aries | FLOW | CD011044.pub3 | Sent to HW | 1 [30] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   clsysrev202412_semantico_20241211174604.tar.gz
  | aries | FLOW | CD011044.pub3 | Published in WOLLIT | 1 [29] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   cdsr_14651858_20241211174500#0000N90000.zip
  | system | FLOW | CD011044 | Content online |   | ContentOnline{deliveryId='cdsr_14651858_20241211174500#0000N90000.zip',   rawData=', transactionId='', sourceSystem='WOLLIT',   eventType='CONTENT_ONLINE', doi='10.1002/14651858',   endedAtTime='2024-12-11T17:46:00.527Z', messages='[]',   deliveryId='cdsr_14651858_20241211174500#0000N90000.zip',   workflowEventGroup='[]', firstPublishedOnline=false, fullGroup=false,   hasPart='[Part{doi='10.1002/14651858.CD011044.pub3'}]'}', pubDates=There are   no pub dates, originalTime='2024-12-11T17:46:00.527Z', firstPublishedOnline=false,   bt=clsysrev.CDSR, recordName='CD011044', recordNumber=200011044, pubNumber=3,   eventName='CONTENT_ONLINE', eventDate=Wed Dec 11 17:46:00 UTC 2024,   dest=WOLLIT}
  | WOLLIT | FILE | cdsr_14651858_20241211174500#0000N90000.zip | Publication event received |   | CONTENT_ONLINE
  | literatum | DB | cdsr_14651858_20241211174500#0000N90000.zip | Sending successful |   |  
  | literatum | FILE | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Sending successful |   |  
  | aries | FLOW | CD011044.pub3 | Sent to WOLLIT | 1 [24] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]   cdsr_14651858_20241211174500#0000N90000.zip
  | system | PROCESS | PackageUpload | Process completed |   | process id=1, SUCCESSFUL
  | system | FILE | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Start publishing |   |  
  | system | FILE | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Loading completed |   | loaded successfully
  | aries | FLOW | CD011044.pub3 | Publishing Started | 1 [20] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]
  | aries | FLOW | CD011044.pub3 | Created | 1 [19] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]
  | aries | FLOW | CD011044.pub3 | Saved | 1 [18] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]
  | system | PROCESS | RenderFOP | Process completed |   | process id=4, SUCCESSFUL
  | system | FILE | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Rendering completed |   | processId=5, plan=pdf_fop [4],   success=true, completed=true
  | aries | FLOW | CD011044.pub3 | Rendered | 1 [15] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]
  | system | PROCESS | RenderFOP | Process started |   | process id=4, STARTED
  | system | PROCESS | JatsToWml3gConversion | Process completed |   | process id=3, SUCCESSFUL
  | aries | FLOW | CD011044.pub3 | Converted | 1 [12] | R UPDATED_CON_CHANGED   clReviewIntervention [v.3.0]   [COCHRANEEMD-2022-00687]
  | system | PROCESS | JatsToWml3gConversion | Process started |   | process id=3, STARTED
  | system | PROCESS | PackageUnpack | Process completed |   | process id=2, SUCCESSFUL
  | system | FILE | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Records created |   | 1
  | aries | FLOW | CD011044.pub3 | Unpacked | 1 [8] | R UPDATED_CON_CHANGED [v.3.0]   [COCHRANEEMD-2022-00687]   cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip
  | aries-ack-deliver | DB | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip | Sending successful |   |  
  | aries | FLOW | CD011044.pub3 | Acknowledged on Received (Aries) | 1 [6] | R UPDATED_CON_CHANGED [v.3.0]   [COCHRANEEMD-2022-00687]   cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip
  | aries-ack-deliver | DB | CD011044.pub3 | Acknowledgement started |   | cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip
  | aries | FLOW | CD011044.pub3 | Validated | 1 [4] | R UPDATED_CON_CHANGED [v.3.0]   [COCHRANEEMD-2022-00687]   cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip
  | aries | FLOW | CD011044.pub3 | Received | 1 [3] | R UPDATED_CON_CHANGED [v.3.0]   [COCHRANEEMD-2022-00687]   cemd_07bacd22-2160-4af5-a4a6-0a9beef46753.zip
  | system | PROCESS | PackageUnpack | Process started |   | process id=2, STARTED
  | system | PROCESS | PackageUpload | Process started |   | process id=1, STARTED

