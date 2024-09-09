System Requirements Specifications

* Actors
  * Automatic Trigger
  * Event Processor
  * UI User
  * DMZ User
  * Administrator
* Use Cases
  * Automatic Trigger
    * CCA content publishing
      * Get package from FTP folder
      * Process package
      * Send notification
    * CDSR content Publishing
      * Get package from XFER SFTP folder
      * Process package (unpack convert store)
      * ASAP send packages to subscribers (HW, WOL) according to package descriptions
      * Cleanup source XFER SFTP folder but not the local data
    * CDSR content update and adding\removing translation
      * same as publishing (except updates - they do not sent to WOL)
    * CDSR content Scheduled publication
      * same as above but at date specified in metadata 
    * CDSR content Scheduled publication cancellation
      * Get SPD- package from XFER SFTP cancelation folder
      * Process package (unpack convert store)
      * ASAP send packages to subscribers HW according to package descriptions
      * Cleanup source XFER SFTP folder but not the local data
    * CDSR content Mesh update for Medhand
    * Editorial content Content Publishing
    * CENTRAL monthly (last month day) content processing
      * same as publishing
    * MeSH monthly updates processing
    * MeSH yearly updates processing
    * Local send packages yearly cleanup
    * Local packages 3-yearly archival
  * Event Processor
    * HW publish event processing
      * get publish date
      * convert to wiley ml and send package to DS
    * HW cancel event processing
      * get publish date
    * WOL publish event processing
  * UI User
  * Administrator
    * MeSH yearly updates processing
* Data Formats
    * Input packages
    * Input events
    * Notifications
* Glossary
