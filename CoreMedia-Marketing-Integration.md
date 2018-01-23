![Status: Active](https://documentation.coremedia.com/badges/badge_status_active.png "Status: Active")
![For CoreMedia CMS](https://documentation.coremedia.com/badges/badge_coremedia_cms.png "For CoreMedia CMS")
![Tested: 9.1707.3](https://documentation.coremedia.com/badges/badge_tested_coremedia_9-1710-1.png "Tested: 9.1710.1")

![CoreMedia Labs Logo](https://documentation.coremedia.com/badges/banner_coremedia_labs_wide.png "CoreMedia Labs Logo Title Text")


# Abstract

The CoreMedia Marketing Integration is a _Blueprint_ extension based on the latest CoreMedia release.

The current implementation supports connections for 
* IBM Silverpop
* Salesforce Marketing Cloud

The following sections describe how you can add it to workspace, build and configure it.



# Installation

The marketing extension can be installed either as maven dependency or from sources.

## Installation using the Maven Dependency

* Go to workspace-configuration/extensions
* Download the extensions tool by executing

```
mvn dependency:copy -Dartifact=com.coremedia.tools.extensions:extensions:LATEST:jar:all -DlocalRepositoryDirectory=extensions-tool -Dtransitive=false -DoutputDirectory=tool -Dmdep.stripVersion=true -Dmdep.stripClassifier=true
```

* Add the dependency to your extensions.properties file: com.coremedia.blueprint:marketing:1.0
* Update your extension dependencies:

```
java -jar tool/extensions.jar --task synchronize --extension-config-file extension-config.properties --task-input-file extensions.properties
```

* Rebuild your workspace

Since the marketing integration is an extension, it has to be added as one to the CoreMedia workspace:

* Clone this project into the extensions folder of your CoreMedia workspace
* Adept the _groupId_ and project version of the pom.xml files if required 
* Add entry 'marketing' to file 'workspace-configuration/extensions/managed-extensions.txt'
* Got to folder 'workspace-configuration/extensions/' and use maven command 
```xml
mvn dependency:copy -Dartifact=com.coremedia.tools.extensions:extensions:LATEST:jar:all -DlocalRepositoryDirectory=extensions-tool -Dtransitive=false -DoutputDirectory=tool -Dmdep.stripVersion=true -Dmdep.stripClassifier=true
```

* In the same folder, execute:
```xml
java -jar tool/extensions.jar --task synchronize --extension-config-file extension-config.properties --task-input-file managed-extensions.txt

```

* Rebuild the workspace.
* Start the Studio and continue with the content and Studio configuration

See also:
https://documentation.coremedia.com/cms-9/artifacts/1710/webhelp/coremedia-en/content/projectExtensions.html

### Marketing Connections and Services

Every marketing system integration contains of a connection and services that are attached to the connection.
Currently, the only service is the _NewsletterService_ which is implemented for IBM, Salesforce and Marketo.



# Marketing System Connection Configuration

The connection settings for the marketing systems is configured via content.
Depending on the marketing system, different credentials have to be set
in the corresponding struct property of the settings document 'MarketingSettings' in folder '/Settings/Options/Settings'.
The example below shows the configuration entries for the marketing systems IBM and Salesforce.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CMSettings folder="/Settings/Options/Settings" name="MarketingSettings"
            xmlns:cmexport="http://www.coremedia.com/2012/cmexport">
  <locale></locale>
  <master>
  </master>
  <settings>
    <Struct xmlns="http://www.coremedia.com/2008/struct" xmlns:xlink="http://www.w3.org/1999/xlink">
      <StructListProperty Name="marketingConnections">
        <Struct>
          <StringProperty Name="connectionId">ibm1</StringProperty>
          <StringProperty Name="connectionType">ibm</StringProperty>
          <StringProperty Name="contactId"></StringProperty>
          <StringProperty Name="vendorName">IBM Silverpop</StringProperty>
          <StringProperty Name="vendorVersion"></StringProperty>
          <StringProperty Name="vendorUrl"></StringProperty>
          <BooleanProperty Name="enabled">true</BooleanProperty>
          <StringProperty Name="url">http://pilot.silverpop.com</StringProperty>
          <StringProperty Name="clientId"></StringProperty>
          <StringProperty Name="clientSecret"></StringProperty>
          <StringProperty Name="refreshToken"></StringProperty>
        </Struct>
        <Struct>
          <StringProperty Name="connectionId">sfmc1</StringProperty>
          <StringProperty Name="connectionType">sfmc</StringProperty>
          <StringProperty Name="vendorName">Salesforce Marketing Cloud</StringProperty>
          <StringProperty Name="vendorVersion"></StringProperty>
          <StringProperty Name="vendorUrl"></StringProperty>
          <BooleanProperty Name="enabled">true</BooleanProperty>
          <StringProperty Name="clientId"></StringProperty>
          <StringProperty Name="clientSecret"></StringProperty>
        </Struct>
      </StructListProperty>
    </Struct>
  </settings>
  <identifier></identifier>
</CMSettings>
```

Properties:
* _connectionId_: The connection identifier used by services.
* _connectionType_: The property value must match the bean name suffix of Spring bean class _MarketingConnection_.
* _vendorName_: The name of the marketing system, used for the newsletter integration.
* _vendorVersion_: The vendor version, optional.
* _vendorUrl_: The vendor version, optional.
* _enabled_: Allows to disable the marketing system.

Additional properties are marketing system specific and differ depending on the authentication mechanism used by each vendor.
Note that the _connectionType_ value will result in creation of a Spring bean of type _MarketingConnection_, e.g.
 
 ```xml
 <bean id="marketing:ibm" class="com.coremedia.blueprint.marketing.MarketingConnection">
   <property name="newsletterService" ref="ibmNewsletterService"/>
 </bean>
 ```
 
The declaration of this bean can be found in the file _component-marketing-ibm.xml_.
So for every new _marketingConnections_ entry in this settings document, a new instance of the matching _MarketingConnection_ bean
is created.
 
 
# Newsletter Service Configuration (Content)

So far, we have only setup the connection data for a marketing system. Since the actual 'work' is done by service
classes which are injected to the _MarketingConnection_ we have to setup the configuration for these services too.

For the _NewsletterService_, the following settings document must be created in the folder '/Settings/Options/Settings'.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CMSettings folder="/Settings/Options/Settings" name="NewsletterSettings"
            xmlns:cmexport="http://www.coremedia.com/2012/cmexport">
  <locale></locale>
  <master>
  </master>
  <settings>
    <Struct xmlns="http://www.coremedia.com/2008/struct" xmlns:xlink="http://www.w3.org/1999/xlink">
      <StructListProperty Name="newsletters">
        <Struct>
          <StringProperty Name="newsletterId">ibm</StringProperty>
          <StringProperty Name="newsletterTheme">Newsletter</StringProperty>
          <StringProperty Name="marketingConnectionId">ibm1</StringProperty>
          <StringProperty Name="mailFromName">CoreMedia Marketing Newsletter</StringProperty>
          <StringProperty Name="mailFromAddress">info@coremedia.com</StringProperty>
          <StringProperty Name="mailReplyTo">info@coremedia.com</StringProperty>
          <StringProperty Name="deepLinkTemplate">https://pilot.silverpop.com/ux/#/composer/{0}</StringProperty>
          <StringProperty Name="liveCaeUrl">ENTER YOUR CAE HOST HERE</StringProperty>
          <StringProperty Name="folderPath">/</StringProperty>
        </Struct>
        <Struct>
          <StringProperty Name="newsletterId">sfmc</StringProperty>
          <StringProperty Name="newsletterTheme">Newsletter</StringProperty>
          <StringProperty Name="marketingConnectionId">sfmc1</StringProperty>
          <StringProperty Name="mailFromName">CoreMedia Marketing Newsletter</StringProperty>
          <StringProperty Name="mailFromAddress">info@coremedia.com</StringProperty>
          <StringProperty Name="mailReplyTo">info@coremedia.com</StringProperty>
          <StringProperty Name="deepLinkTemplate"></StringProperty>
          <StringProperty Name="liveCaeUrl">ENTER YOUR CAE HOST HERE</StringProperty>
        </Struct>
      </StructListProperty>
    </Struct>
  </settings>
  <identifier></identifier>
</CMSettings>
```


Once again, this example shows the example configuration for newsletter services of IBM and Salesforce.
The properties are:

* _newsletterId_: Used to identify the the newsletter configuration.
* _newsletterTheme_: The theme that should be used for the newsletter template generation. Note that only pages that have this setting will show the corresponding newsletter formular.
* _marketingConnectionId_: This id must match the _connectionId_ configured in the _MarketingSettings_.
* _deepLinkTemplate_: The template is used to open the pushed mail template in the marketing system's UI.
* _liveCaeUrl_: The URL of the CAE that will serve the newsletter request and is used to generate the template that is pushed to the marketing system.

# Newsletter Service Configuration (Studio)

The newsletter system integration for the Studio is implemented by adding an additional tab 'Marketing' to 
the formular definition of pages. This tab is added via plugin-rules in the _MarketingStudioPlugin.mxml_.
It contains the _MarketingForm_ component where the _NewsletterForm_ is added, including the newsletter id that should be used.

```xml
<newsletter:items>
  <newsletter:NewsletterForm newsletterId="ibm" />
  <newsletter:NewsletterForm newsletterId="sfmc" />
</newsletter:items>
```

The example shows the _NewsletterForm_ definition for both newsletter systems: IBM and Salesforce.

[[images/newsletter.png|Studio Newsletter Integration]]

For other 'regular' pages, the marketing tab is still visible, but the _Newsletter_ form shows the hint
that the page does not have a matching theme to be pushed as newsletter template. 

[[images/empty_newsletter.png|Studio Newsletter Integration]]

