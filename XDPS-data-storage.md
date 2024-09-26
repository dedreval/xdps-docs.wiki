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
  * clsysrev
    * entire		<- тут собраны все CDSR(?) текущего issue
      * abstracts-tmp
      * jats	<- статьи в формате JATS
      * missed	<- куча каких то XML - почему missed непонятно
      * missed_wml21
      * ml3g	<- статьи в формате Wiley ML 3G
      * ml3g-tmp
      * ml3g-wol
      * norevman_wml21
      * revman
      * rnd_html
      * rnd_pdf
      * rnd_pdf_fop
      * src
    * downloaded 		<-- original packages as they found on server
      * aries                   <-- original packages as is from aries server
    * manuallyAmendedPDFs	<-- old junk
    * temp
    * withdrawn_CDSR
  * cms
  * repository_rendering
  * content-data