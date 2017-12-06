# Abstract

The CoreMedia Marketing Integration is a _Blueprint_ extension based on the latest CoreMedia release.

The current implementation supports connections for 
* IBM Silverpop
* Salesforce Marketing Cloud

The following sections describe how you can add it to workspace, build and configure it.


# Installation

Since the marketing integration is an extension, it has to be added as one to the CoreMedia workspace:

* Clone this project into the extensions folder of your CoreMedia workspace
* Add 'marketing' to the all-products.txt and use the 
* Rebuild the workspace.

# Configuration

The connection settings for the marketing systems is configured via content.
Depending on the marketing system, different credentials have to be set
in the corresponding struct property of the settings document 'MarketingSettings'.
The example below shows the configuration entries for both marketing systems: IBM and Salesforce.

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

# Supported Marketing System

