* content _root working directory_--
  * tmp <--- temporary processing storage
    * crg <--- for test processing of archie packs - alternative to soap pulling, not much relevant now after migration to sftp 
    * translation <-- quite old - to be deleted?
    * translation <-- localhost destination of notifications
      * retry-queue <-- localhost destination for undelivered notifications
  * cochrane
    * 196
      * cca			<- содержимое конкретного issue 196 для CCA (?) c различными конвертациями
        * 1726634406729	<-- unix timestamp of upload
          * cca4470 		<-- source CCA content
            * image_n 	<-- source CCA content, images
        * ml3g  		<-- source converted from JATS to wiley ml 3g
        * ml3g-tmp
        * publish		<-- recipient specific formatted output packages
        * publish/ds	<-- Delivery Service format
        * publish/dsMesh	<-- ?
        * publish/semantico
        * publish/whenready
      * clsysrev		<- содержимое конкретного issue 196 для CDSR (?) c различными конвертациями
        * 102390
        * copy
        * input
        * ml3g
        * ml3g-tmp
      * clsysrev/publish
      * clsysrev/rendered-pdf_fop
    * archive 		<- старые issue? 
    * cca			<- тут собраны все CCA(?) текущего issue
      * downloaded 		<- оригиналы контента скачаные с вендорского сервера?
        * cca_2109_09_140.zip 	<- оригинальный пакет
      * entire 		<- 
        * src 		<- 
        * src_backup
      * publish		<- контент сконвертированый в формат подписчика
        * cch		<- контент сконвертированый для CCH (нет его уже)
        * ds		<- контент для Delivery System
        * literatum	<- контент для WOL
        * semantico
        * udw
        * wol
  * clcentral
  * cleditorial
  * clsysre
    * entire		<- тут собраны все CDSR(?) текущего issue
      *abstracts-tmp
2024-09-20 /CT/content/cochrane/clsysrev/entire/jats	<- статьи в формате JATS
2017-05-30 /CT/content/cochrane/clsysrev/entire/missed	<- куча каких то XML - почему missed непонятно
2017-05-30 /CT/content/cochrane/clsysrev/entire/missed_wml21
2024-09-19 /CT/content/cochrane/clsysrev/entire/ml3g	<- статьи в формате Wiley ML 3G
2024-05-31 /CT/content/cochrane/clsysrev/entire/ml3g-tmp
2019-08-22 /CT/content/cochrane/clsysrev/entire/ml3g-wol
2017-09-19 /CT/content/cochrane/clsysrev/entire/norevman_wml21
2020-07-06 /CT/content/cochrane/clsysrev/entire/revman
2024-09-17 /CT/content/cochrane/clsysrev/entire/rnd_html
2024-09-17 /CT/content/cochrane/clsysrev/entire/rnd_pdf
2024-09-20 /CT/content/cochrane/clsysrev/entire/rnd_pdf_fop
2024-05-27 /CT/content/cochrane/clsysrev/entire/src

2021-11-15 /CT/content/cochrane/downloaded 		<-- all content downloaded from aries xfer sftp server
2015-11-17 /CT/content/cochrane/manuallyAmendedPDFs	<-- old junk
2024-09-03 /CT/content/cochrane/temp
2009-01-08 /CT/content/cochrane/withdrawn_CDSR

2017-08-04 /CT/content/cms
2024-09-20 /CT/content/repository_rendering
2017-08-01 /CT/content/content-data
