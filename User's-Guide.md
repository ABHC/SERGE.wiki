# Carry out your technology watch with Serge

- [Introduction](#introduction)
- [Results page](#results-page)
- [Configuration page](#configuration-page)
  - [General configuration](#general-configuration)
  - [Watch configuration](#watch-configuration)
    - [News](#news)
    - [Scientific](#scientific)
    - [Patents](#patents)
- [Description of "watchpack"](#description-of-watchpack)
  - [Add a watchpack](#add-a-watchpack)
  - [Create/Edit a watchpack](#createedit-a-watchpack)
- [Premium](#premium)
- [Email Serge](#email-serge)
- [Other notes](#other-notes)
- [Features to come](#features-to-come)


## Introduction

Serge (Serge Explore, Research and Generates Email) is a free tool to carry out a technological and brand image watch.
It allows the daily retrieval of important information in the media, scientific publications, WIPO (World Intellectual Property Organization) patents or social networks.
It is highly configurable to track a large number of media with keywords associated to them and save time on your watch.
The results can be communicated on a web page, in the form of email, RSS feeds or SMS.

The beta test is free with all premium options on [vigiserge.eu](https://vigiserge.eu/).

## Results page

On the results page, you will see Serge's search results.

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_watch_result_num.png)
1. **Section tabs** : Links to research results on news, scientific articles or patents.
2. **Title** : Clicking on the title of the article will take you to the article.
3. **Keyword** : Keyword with which the article was selected.
4. **Source** : Clicking on the source will take you to the RSS feed containing the related article.
5. **Date** : The date of the article.
6. **Send** : Was the article sent by email ? (only available for premium customers)
7. **read** : Has the article been read?
8. **Wiki** : Clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_Wiki.png) will add the article or patent to your Wiki. (functionality not implemented at the moment)

## Configuration page

On this page, you can configure Serge, as well as the keywords and sources that Serge uses to perform his searches.

### General configuration

### Account information

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_account_information_num.png)
1. **Premium presentation** : By clicking on "Premium presentation", slides will appear to inform you about the advantages of the premium.
2. **User guide** : Clicking on "User Guide" will take you to this guide.
3. **RSS links** : You can access the results of your watch thanks to RSS feeds. (only available for premium customers)

### Premium Information

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_premium_information.png)
Here, you have information about your premium account
* The expiration date of your subscription.
* The number of SMS messages remaining.
* Payment history for your subscription and SMS purchases.
You can also access the pages to extend your premium subscription and buy more SMS.

### Settings

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_settings_num.png)
1. **Change your passphrase** : To change your passphrase, you will be asked to enter your email address. You will then receive a link in your mailbox that will take you to the form to change your password.
2. **Change your language** : You can change the interface language.
3. **Change your background** : You can choose the background of the results page.
4. **Delete my account** : By clicking on "Delete my account", you will be asked to confirm the deletion of the account. You will then have 48 hours to cancel the account deletion by sending an email to support@cairn-devices.eu.
5. **Drop-down menus** : More settings are contained in these drop-down menus. Their description in the rest of this guide.

### Mail configuration

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_settings_email_num.png)
1. **Your email** : You can change your email address by entering the new address and clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_validation.png).
2. **Sending condition** : You can, here, set up the email sending for your watch.
3. **Communication of results** : Activate here the sending of your watch by email.
4. **Sorting for links in email**.

### SMS and Privacy configuration

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_settings_sms_privacy_num.png)
1. **Your phone number** : You can add your phone number by filling in the form and clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_validation.png).
2. **Communication of results** : Activate, here, the sending of your watch by SMS.
3. **Read monitoring** : In order to inform you if you have already read an article, we save the links you clicked, you can disable this feature right here.
4. **Delete history** : You can delete articles from your results page. However, Serge may suggest articles that you have already read.

### Watchpacks management

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_watchpack_management_num.png)
You have, here, the links towards the creation or the addition of Watchpack. You also have a list of the Watchpacks you are currently using, which you can delete at any time.
We'll come back to the Watchpacks in this guide later.

### Watch configuration

This part presents the settings of the sources and keywords that Serge will use to select the news, scientific articles and patents that are likely to interest you.

### News

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_news_management_num.png)
1. **Add my own source** : You can add any RSS feed or website URL. In the case of a website, Serge will search the RSS feeds on the page and add them to your list of sources.
2. **Add a keyword** : You can apply keywords to a source to restrict searches. A source without a keyword will not produce any results.
3. **The list of your sources and keywords** : Each source (in orange) is sorted alphabetically (The source title corresponds to the RSS feed title). Under each source, you will find your keywords, also sorted alphabetically. You can disable a source or a keyword by clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Disable.png) and you can also delete a source or a keyword by clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/TrashRed.png).

> Notes :
> * You can use the ":all" tag to get all articles from a source. Indeed, if you do not specify any keyword, Serge will ignore the source.
> * With the ":alert" tag followed by a space and a keyword, you will be notified as soon as Serge finds a result. If you activate the option to receive alerts by SMS, Serge will notify you directly on your phone that an article corresponding to your request has been found and will allow you to access it via a link inserted in the SMS. (only available for premium customers)
> * To avoid confusion, you can use the "+" symbol to search for two keywords for an article.
> 
> Example : You want information about the planet Mars. Put only the keyword "Mars" can be confusing with the chocolate bar and Serge will suggest inappropriate items. By adding 2 keywords linked with the symbol "+" like this : "Mars+Planet", Serge will search in the same article these 2 words and will limit considerably the sending of unwanted articles.

### Scientific

For the management of the scientific watch, you do not need to add sources, because we have already selected several libraries and publishers.
Create a query and Serge will forward your query to the various publishers and libraries.

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_scientific_management_num.png)
1. **Creating your query** : Search for a keyword in a specific field of a scientific article or throughout the article. Search for another keyword and link your searches with the logical operators AND, OR and NOT. Organize your query by adding parentheses. To add a new line and expand your query (and thus increase the number of fields available), click the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_retour_chariot.png).
2. **List of your queries** : Activate or deactivate your query by clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Disable.png). Delete your query by clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/TrashRed.png). To edit a query, click on the query you want to edit and it will appear in the query creation forms.

You will find the list of scientific article databases used by Serge, on this [page](https://github.com/ABHC/SERGE/wiki/Liste-des-sources).

### Patents

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_patent_management.png)
In the same spirit as the search for scientific articles, Serge uses the services of WIPO (World Intellectual Property Organization) to find answers to your queries.
As in scientific article searches, you can search for a keyword in a specific part of a patent, add as many keywords as you wish and link your searches with the logical AND and OR operators by clicking on the operator.
This section works in the same way as the section on searching for scientific articles.

## Description of "watchpack"

A watchpack is a set of sources and keywords already configured. The addition of a watchpack allows you to perform a watch on a given theme without having to add sources and keywords manually.
By adding a watchpack to your account, you get all the sources and keywords associated with the watchpack in your account. Once a Watchpack has been added to your account, you can modify your sources and keywords without changing the configuration of the watchpack.
It's a very good idea to start using Serge by adding a watchpack that interests you and to refine your searches by adding other sources or keywords.

### Add a watchpack

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_add_watchpack_num.png)
1. **Adding a watchpack** : By clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_Ajout_WatchPack.png), the watchpack will be added to your list.
2. **Name** : The name of the watchpack.
3. **Author** : The author of the watchpack.
4. **Category** : The category of the watchpack.
5. **Date** : The date of creation of the watchpack.
6. **All languages** : Language filter. By clicking on "All languages", a drop-down menu will appear allowing you to filter the watchpacks by language.
7. **Rate** : Each watchpack has a "Star" rating. By clicking on the icon ★ you add a "Star" to the note of the watchpack. By clicking again you remove this "Star" from the watchpack.

### Create/Edit a watchpack

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/English_ver/Serge_create_watchpack_num.png)
1. **New watch Pack** : Via this drop-down menu, you can choose to create a newwatch pack or edit a watchpack that you have already created. In editing, the name appears in the form so that you can edit it as you wish.
2. **Language and category** : Enter the dominant language of your watchpackage and give a category to your watchpackage.
3. **Description** : Give a description to your watch pack. Your description must have a minimum of 50 characters.

Once you have filled in the various forms (or edited the existing pack) you can click on "Create watch pack" (or "Save watch pack").
Now that you have created the Watch Pack, the "News management", "Science watch management" and "Patent watch management" sections appear and you can add sources, keywords and queries as before.
> Note : 
>
> Sources added to a watchpack will not be added to your personal account.

## Premium

Serge is a free software (GPLv3) with paying features. Creating an account, adding sources, keywords and queries and viewing results on the site is free.
Sending results by email, SMS and RSS feed is not free.

## Email Serge

If you are a premium subscriber, you can consult Serge's search results directly in your mailbox.

![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/Serge_Mail_Num.png)
1. **List of your articles** : The list of your items is sorted according to your sorting options.
2. **Title of the article** : Clicking on the article title will take you to the article.
3. **Wiki** : Clicking on the icon ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/Doc_Wiki_Mail.png) will add the article or patent to your Wiki. (feature not implemented yet)
> Note :　
>
> You will find in the email footer various links to our sites and our Github page.

## Other notes

* You will find at the bottom of each page a link to a form for reporting bugs ![](https://raw.githubusercontent.com/ABHC/SERGE/master/doc/Screenshot_Serge/ic%C3%B4ne/bug_icon.png).
* You can add several keywords by separating them with commas. Example: "Digital, Electronics, Components".
* In "News management" you can select several keywords, copy and paste them into the keyword addition form. You will notice a comma separating the keywords. This allows you to add the same keywords to multiple sources quickly and without having to rewrite the keywords.
* By adding a source with the URL of a website, Serge will analyze the site to find RSS feeds. At this point, sources may not be added directly to your list. Indeed, on some sites the search can last up to one minute. As a result, when adding, the options page is directly updated but sources may appear later.
* Serge does research every 2 hours.

## Features to come
* Follow-up of agendas
* Trademark follow-up
* Regex support for searches
* Adding a WIKI
* Translate Serge into German, Spanish and Chinese
* Add statistics on the "Configuration" page, in order to optimize the watch settings
* Setting up the search system on Twitter
* Setting up the search system on Facebook
* Improvement of the extension system
* Add documentation for developers
* Add documentation for system administrators (Serge installation and maintenance)
* Add delete button for watchpacks
* Add a system for viewing watchpacks
* Help window to list special keywords
* Add a feature to have a random background
* Add new sources for scientific articles (IEEE, Biorxiv, Elsevier, Springer, etc ...)
* Add a system for managing the legal status of patents
* Cleaning the code
* Add a button to select all the results of a page in order to delete them
* Add a system to export Serge's results in CSV, SQL, XML and plain text (RGPD)
* Add a system to export watchpacks in CSV, SQL, XML and plain text (RGPD)
* Add a science and patent query editing feature in the watchpacks
* Add a private watchpack system for premium users
* Add a fork system for watchpacks
* Improve Serge's responsive design
* Improve the format of the legal page
* Installation of a news system on Serge (blog type) with follow-up via RSS feed
* Security audit