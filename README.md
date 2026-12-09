# newsportal
Deployment in AEM instance
Provided Maven profiles
autoInstallBundle: Install core bundle with the maven-sling-plugin to the felix console.
autoInstallPackage: Install the ui.content and ui.apps content package with the content-package-maven-plugin to the package manager to default author instance on localhost, port 4502. Hostname and port can be changed with the aem.host and aem.port user defined properties.
autoInstallPackagePublish: Install the ui.content and ui.apps content package with the content-package-maven-plugin to the package manager to default publish instance on localhost, port 4503. Hostname and port can be changed with the aem.host and aem.port user defined properties.
Go to the project source parent folder, and execute one of the below command on command prompt:
1.	>mvn clean install
It will compile the full project but would not deploy on your instances. 
Below files should be manually upload to package manager and install.
/ui.apps/target/***.zip
/ui.content/target/***.zip

2.	>mvn clean install -PautoInstallPackage -Padobe-public
Note: Check the pom.xml file for author port.

3.	>mvn clean install -PautoInstallBundle
Auto install the bundle only.

4.	>mvn clean install -PautoInstallPackagePublish -Padobe-public
Note: Check the pom.xml file for author port.

Archetype provides the following modules –>
Core : Core bundle (java code goes here)
it.launcher - Baseline bundle to support Integration Tests with AEM
it.test - Integrations tests
ui.apps - Module for your components,template etc code.
ui.content - Project sample/test content or may be actual content (actual content in codebase is not a good practice)
