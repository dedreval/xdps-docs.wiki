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
      * Send packages to subscribers (HW, WOL, DS) according to package descriptions
      * Cleanup source XFER SFTP folder but not the local data
    * CDSR content update and adding\removing translation
    * CDSR content Scheduled publication
    * CDSR content Scheduled publication cancellation
    * CDSR content Mesh update for Medhand
    * Editorial content Content Publishing
    * CENTRAL content processing
    * MeSH monthly updates processing
    * MeSH yearly updates processing
    * Local send packages yearly cleanup
    * Local packages 3-yearly archival
  * Event Processor
    * HW publish event processing
    * WOL publish event processing
  * UI User
  * Administrator
    * MeSH yearly updates processing
* Data Formats
    * Input packages
    * Input events
    * Notifications
* Glossary
