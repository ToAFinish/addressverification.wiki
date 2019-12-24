> # Introduction to this Implementation Guide
> Introducing all the key components to the Address Verification App for Salesforce

> ## T
his manual will help you through the implementation of the Address Verification App for your Salesforce.com Org.  You can read this chapter if you desire to do so, but most users can probably start at the next chapter, where the installation and configuration instructions begin.
> Thank you for considering our app in your organization.

ICON KEY |
-------- |
Details You Can Skip |
Don’t Miss This! |
Sample Code |
Danger! |

> To succeed in the installation process, you will need to pay close attention to all of the information contained in this manual.  We recommend reading through this first chapter before you begin, and then reading through each section as you work on it.

The Icon Key to the left shows the icons you will be seeing as you go through this manual.  The more advanced readers can skip some of the details as indicated by the appropriate icon.

This manual is a work in progress, so please do take notes and let us know if you run into any issues with the text or if you believe there is a better way to accomplish the tasks we describe.

Most of the configuration, and all of the advanced material, has been moved to an online repository.  You can find it using the link below:

GitHub.com Address Verification Repository |
------------------------------------------ |
https://github.com/ToAFinish/addressverification |

> # Introducing To A Finish

To A Finish™ is a concept company that initially grew out of a desire to improve the Salesforce CRM consulting industry, and eventually moved mostly to creating business apps for Salesforce. Too often we have found the priorities of consulting companies as well as app-makers skewed towards speed and profitability, rather than excellence and long-term success. This is not a blanket statement about all consulting and app companies, rather a general statement of the industry at large.

We believe there is a different way of consulting that will bring ultimate success to any CRM venture. The biggest difference is time. We give special attention to steps that are often rushed or even overlooked entirely in a typical project. Things like in-depth analysis, getting to really know a business, documentation and end-user involvement in the process help us set up a project for success. Ultimately, we must spend the time to do the work until it is absolutely complete; To A Finish™.

We are not guaranteeing our clients will never see a bug or have to rethink initial strategies. Reworking is actually part of the process of achieving success. What we are saying is that our strategies and focus will minimize unforeseen problems and achieve for us an ultimately successful project completion. We put our name on our work and stake our reputation on quality service.

> * Test us. Allow us to show you the difference of doing work To A Finish™.
You can find more about To A Finish at www.toafinish.com

![src9](https://user-images.githubusercontent.com/6853052/67548705-1b448400-f720-11e9-9006-87bdbe1cadea.png)

> When you finish a thing you ought to be able to say to yourself: "There, I am willing to stand for that piece of work. It is not pretty well done; it is done as well as I can do it; done to a complete finish. I will stand for that. I am willing to be judged by it."                      
## - O.S. Marden

> # Introducing the Address Verification App

Features a very simple way to cleanse addresses within your Salesforce or Force.com system. Automatically, or with the touch of a button, addresses on the current record are verified and cleansed. Works in standard or custom objects. 
> _Try it for free for 30 days!  (On the Annual pricing package only…)_

This app works with the top-rated SmartyStreets Address Cleansing service.  It can also work with various other APIs for data augmentation, including company, phone, and soon email verifications as well.

> ![image](https://user-images.githubusercontent.com/6853052/71410527-b055f180-266b-11ea-8c09-22624c8b5799.png)

>
 Address Verification for Salesforce provides buttons on the Account, Contact and Lead layouts which instantly verify and cleanse the standard addresses. Easy instructions for adding buttons for custom objects and/or addresses are provided in later sections of this manual.

If you use SmartyStreets, return statuses are included, along with demographic data like Latitude and Longitude, County Name, FIPs Code, and much more.

_Address Verification is simple in its execution, and powerful in its delivery. Built for service, not for selling._

> # Before You Begin, Requirements

Before you begin working with our app, you must have several components already in place and configured.  We will not cover these components in detail, but will at least point you to where you can get the information you need.

### Salesforce.com
A production system Salesforce.com Org will be needed in order to set up the integration.  A sandbox will be very helpful in this process as well.  Any edition of Salesforce.com should work. 

 ### SmartyStreets Account Option

SmartyStreets offers an address cleansing service, which our app uses. Please keep in mind that SmartyStreets.com is a separate, company from To A Finish LLC which we partner with.  They curate the address information, and we provide the functionality to use their service inside of Salesforce.  
We resell their Address Verifications (and provide a discount on the app if you purchase through us), but you can use your own account with them directly if you choose to do so.  This is possibly recommended in a few cases:

1)	SmartyStreets offers a free monthly plan with 250 verifications.  If your needs are limited to only a few verifications each month, then it might make sense to use an account with them, rather than purchasing through us. 
_* It also makes sense to sign up for this free plan when testing the app._
2)	SmartyStreets offers an unlimited monthly or annual package.  If you are verifying millions of records, this might be a better option for you than one of our packages, though you should carefully price it to make sure.  Contact sales@toafinish.com to discuss your options.
3)	SmartyStreets offers International Verifications (verifications for addresses outside of the United States).  By contract, we cannot resell these verifications, so you will need a secondary account with them if you need International Verifications.

> ![image](https://user-images.githubusercontent.com/6853052/71410832-d5972f80-266c-11ea-9252-c932ef83c057.png)



