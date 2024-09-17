## Update from version control
* Connect via ssh to cochranedev.wiley.com as ctuser
* Go to ~/CT/build
* Checkout required version
* Build application for required environment
## Pre-deployment steps
* Connect to required environment
* Go to JBOSS_INSTALLATION_DIR/standalone/configuration/cochrane-props/cms/cms-cochrane.properties
* Turn off properties for content pulling from SFTP for CCA and CDSR including:
  * cms.cochrane.archie.download=true - change to false
  * cms.cochrane.aries.download.sftp=true - change to false
  * cms.cochrane.cca.download.enabled=true - change to false
* Navigate to XML Database Publishing System > Admin and use Reload Configuration link to apply properties change