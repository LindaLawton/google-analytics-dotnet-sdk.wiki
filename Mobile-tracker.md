When you create a web property on Google Analytics you have the option of selecting Mobile or Web trackers.  Mobile trackers are designed for use with mobile applications.   The main difference is that everything runs on Screen views, as opposed to page views when we are talking about websites.

The easiest way to create a mobile tracker is to use the following code.  

    var webPropertyId = "UA-59183475-6"
    var trackerMobile = TrackerBuilder.BuildMobileTracker(webPropertyId);

In this case the library will attempt to create some default values for [application name](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#an), [application version](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#av), and [application id](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#aid).  These values are technically not required by Google Analytics but I find them to be valuable analytics information and have decided to set them as default.

You can set these values as well if you choose, by using the following line of code.

    var trackerMobile = TrackerBuilder.BuildMobileTracker(webPropertyId , "My awsom app","1.0.0", "Daimto.analytics.app");

_Please remember to set your own web property id and not use the one i have set here._


## Tip

If you are having issues creating a mobile site on Google Analytics without adding Firebase.  The trick is to create a web one first.  Then after you have created a web one you can go in and add an additional property this time you will be allowed to choose a mobile one without being required to go though Firebase.    