> # Setting Up Autocomplete

> _Setting Up Auto completion and Immediate Verification on Insert and Edit of records_

# I
n this section you will learn to configure the autocomplete feature in your Salesforce org.  This feature is provided free with the app, but needs to be configured.  SmartyStreets does not charge you for API calls when you use this, but when you press the “Save” button, it then sends a regular verification call to SmartyStreets, and this one is charged.  As with the previous steps, we need to switch to the “Setup” area. 

> ![image](https://user-images.githubusercontent.com/6853052/71465244-09e02c80-27e2-11ea-8772-4ce6804e2190.png)

> ## Initial Configuration

1)	Ensure that you have completed the **Enabling Autocomplete** section in Chapter 2 to set up the web key in the configuration page.  This will open up the SmartyStreets Autocomplete API to allow processing your addresses.  Note that you may need to do this in any Sandbox as well as in your Production org.
2)	Next, for the object that you want to set up, you will need to look at the layouts that are being used, and for each one, please ensure that it contains a section called “Address Information” with the address field(s) inside of it.
