### FlagCookies help and documentation

*Note:* This add-on is aimed at power users. By default it does nothing on its own. In order to get the most out of it, you have to define your own rules for websites or at least make some decisions in order to get the most out of the add-on. Also, in case you use payment services, be advised to disable the "Global flag" feature temporarily. For example when using Paypal.com or similar shopping or payment providers websites.

#### *Long story made short*
1) Use `Global mode` if you are surfing, this will remove all kind of cookies while you browsing the web if not protected by `profile` mode.

2) Use `Auto flag` settings which will remove all cookies for one website/domain - this can be useful if you only want to automatically remove these page cookies every time you are surfing on it.

3) Use `Profile mode` either globally for a website, protecting all cookies of that domain if nothing no cookies are picked. Or protect single cookies even when `Global flag` or `Auto flag` modes are active.

### Screenshot
![Flag Cookies main user interface](https://www.picflash.org/img/2018/08/25/ybej6vhug3o5vp5.png "Flag Cookies main interface")

#### General information

FlagCookies does distinguish between http(s)://domain.com [domain] and http(s)://subdomain.domain.com [subdomain]. This means, every setting you apply to [domain] is *****not*** automatically applied to [subdomain] or in the opposite direction.

In particular this affects __'PROFILE'__ mode, __'profile mode cookies'__ and the __'AUTO FLAG'__ mode. __'GLOBAL'__ mode instead is applied to all and every domain when active/turned on.

Cookies are in general handled by FlagCookies on a website request, so if you load the webpage or while browsing it - it's applying your current cookie settings for the particular domain.

At every time, you see at the top of the main window:

1) The [domain] and or [subdomain] name FlagCookies detected and is active for.

2) The active __'container group'__ or __'context name'__ FlagCookies operates on and in which context it's settings apply to and are stored in.

The __'container group'__, if supported by your browser, tells FlagCookies in which context settings should be stored and how domains and domain cookies should be treated.
For example, if there is a __'container group'__ called 'shopping' and one called 'banking'. FlagCookies then supports different settings for [domain] or [subdomain] in 'shopping' versus the exact same website(s) in 'banking'.

**NOTE:** Not all browsers support this at the moment of writing. In case you are not using any 'container' related extension or add-on, this will not affect the way Flag Cookies is working and you can use it as is.


#### How it works

When you surf the web, FlagCookies tries to detect every cookie [domain] or [subdomain] is storing in your browser. In addition to this, any third-party cookies, for example from a possible tracking webpage or another domain the webpage loads information from, is detected and displayed in the __'COOKIES'__ view.

The __'COOKIES'__ view, which is active by default when you open FlagCookies, is the main place where you can control what to do with the cookies, more on this later.
You also can reach the cookies view at above center of the FlagCookies window, at every time, clicking on the labeled button __'COOKIES'__, the one with the cookie in front of it!


***
### What you see there in the 'main views' (COOKIES, FLAGGED, PERMITTED)

What will you see in general?
If the website you are viewing uses no cookies or no cookies are detected, you see a message:
__'No active cookies for domain, you might need to reload the tab'__ - which means the website does not use any cookies or you need to reload the tab one time in order for FlagCookies to detect the website cookies, if any are present.

Second option, you will see a list of the cookies.
Those are displayed by __'name'__ and secondly by __'value'__ so you know what information might be stored on your computer by the website using cookies.
Every __'main view'__ will display this two basic cookie information, so you always see: the name and the value of the cookie.
Please note, __'COOKIES'__ as main view has a lot more controls, __'FLAGGED'__ and __'PERMITTED'__ in the center, always at hand - are empty by default as this are explicitly flagged or permitted cookies by yourself.

Don't be confused what all this means, it will be clear once the __'COOKIES'__ view is explained in more detail.


***
### Basic usage
#### The __'COOKIES'__ button and view

If cookies are detected (this might need a webpage reload in some cases) FlagCookies will list all detected domain cookies the main cookie view.
That is the default view which opens, when you open FlagCookies using the toolbar icon. But you can reach it any time, at the very top of the window by clicking on the __'COOKIES'__ button, like the __'HELP'__ and __'FLAGGED'__ and __'PERMITTED'__ views.

What you see in the main view, from left to right:
You see the __'cookie flag switch'__ for the cookie.
Secondly, you see the cookie name and below the value of the cookie, how it's stored in your browser.
On the very right, you see a __'key icon'.__

What does this mean?
The __'cookie flag switch':__
The cookie flag switch controls how cookies are handled inside FlagCookies. By default te cookie flag switch is set to __'Unhandled'__. This means, there is no action taken by FlagCookies on this cookie at this moment. There is also a information provided, if you hover the mouse over the switch, which gives you more information about it's current state inside FlagCookies.

If you click on it once, it will turn to __'Flagged'__.
__'Flagged'__ basically tells FlagCookies: If you encounter this cookie at this domain.com or sub.domain.com website, remove/delete it, if present.
You can hover your mouse over the switch to receive more help and information.

If you click it once more, it will turn to __'Permitted'__.
__'Permitted'__ simply tells FlagCookies, allow this cookie for this domain. This cookie will not be removed by __'GLOBAL'__ or __'AUTO FLAG'__ modes. More about the __'operating modes'__ afterwards.

Following up, the __'key icon'__:
The __'key icon'__ enables you to configure __'profile mode cookies'__.
If you click on it, the button color changes and displays that the cookie is set as profile cookie. This tells FlagCookies to 'protect' this cookie from being deleted by __'GLOBAL'__ or __'AUTO FLAG'__ mode.
This is basically the key if you want to have random cookies removed, but keeping the cookies which are required to use a website or while having an account in a service.
But it's to remember when setting 'profile mode cookies' - __'PROFILE'__, at the very top of the the window, has to be enabled in order to apply this 'protection' to the cookies.

You might wonder why __'PROFILE'__ has to be enabled, simply put:
You can directly control if you want to allow a __'profile mode cookie'__ by enabling __'PROFILE'__ mode. If you are not logged into an account or service anymore, you can deactivate 'PROFILE' so cookies can be removed by __'GLOBAL'__ or __'AUTO FLAG'__ mode.

If you change your mind and you want to remove the __'profile mode cookie'__, you can do so using the __'COOKIES'__ view, if the cookie is currently active or by visiting the __'PREFERENCES'__ and click the __'dumpster' icon__ for the particular cookie in the area __'LOGGED IN PROFILE'__ at any time.

With __'flag switch'__ and the __'key icon'__ for __'profile mode cookies'__, you can control the basics, of what FlagCookies is capable of doing.

Please note:
You can get more information about the present cookie flag, if you hover over the __'cookie flag'__ switch/button and even more information if you hover the mouse over the __'Flag legend'__ and the corresponding icon/name __'Unhandled'__, __'Flagged'__ and __'Permitted'__, __'Auto flagged'__ at the very bottom of FlagCookies main window at any time.
For the sake of completeness __'Auto flagged'__ state is used by __'GLOBAL'__ and __'AUTO FLAG'__ mode.

And most important:
Those 'basic' settings won't break anything badly. But you might refer to the __'Troubleshooting'__ section later on.
[Note: The troubleshooting section is work in progress.]

If a cookie is deleted by FlagCookies if its state is set to __'Flagged'__ the website will try to set the cookie again and storing it again in your browser, this is most likely the case.
If you think you made a mistake by __'flagging'__ a cookie, but it's not shown in the __'COOKIES'__ view to change it settings, you always can go to __'PREFERENCES'__ and __'DELETE DOMAIN SETTINGS'__, which will remove all cookie settings for this domain you are currently viewing.
In any  case, if you think you cannot undo a custom setting, you can go to __'PREFERENCES'__ and __'DELETE ALL STORED SETTINGS'__ of FlagCookies. Please note, this removes all cookie settings and stored data!


***
#### The __'FLAGGED'__ and __'PERMITTED'__ buttons and views

Those views are almost identical to each other.
Both views are by default empty, but if you __'Flagged'__ a cookie, it's displayed in the __'FLAGGED'__ view and if you __'Permitted'__ a cookie, it's shown in the __'PERMITTED'__ view.
They show a button and the cookie name and value.
If you click the button, the cookie state becomes removed and resets, meaning: If it's state is __'Flagged'__, it turns to __'Unhandled'__ or in case __'GLOBAL'__ or __'ATUO FLAG'__ is enabled, the cookies state is set to __'Auto flagged'__, the same goes for the __'PERMITTED'__ view and __'permitted'__ cookies which turn either to __'Unhandled'__ or __'Auto flagged'__.

It's a shorthand, if a website does set a lot of cookies and many custom settings are applied to.


***
### Operating modes
#### __'GLOBAL'__ mode

__'GLOBAL'__ mode works on all domains and is, most likely, the most often used __'protection'__ mode against tracking by cookies in general as it flags every cookie by default, for every domain encountered.
For example, when surfing the web and you don't know if a website might use tracking cookies or any other third party website being loaded, having __'Global'__ activated will automatically remove every cookie FlagCookies detects, if the cookie is not explicitly __'Permitted'__, set as __'profile  mode cookie'__ or the domain has activated __'PROFILE'__ mode without any profile mode cookies.

You can activate or deactivate it at any time, using the button __'GLOBAL'__ button at the very top of the main window.


***
#### __'AUTO FLAG'__ mode

__'AUTO FLAG'__ mode is very similar to __'GLOBAL'__ mode. The main difference is, its only working on the particular domain.
Basically it will remove all discovered cookies for http(s)://domain.com ***or*** http(s)://subdomain.domain.com - only, not other domains like __'GLOBAL'__ mode does.

Please note: Third party cookies, which are cross-loaded from this website or domain, are removed by this mode.


***
#### __'PROFILE'__ mode

__'PROFILE'__ mode itself has two key functionalities:
Firstly, if you enable __'profile mode cookies'__, __'PROFILE' mode__ will protect those cookies from removal by __'Flagged'__ state, __'GLOBAL'__ and __'AUTO FLAG'__ modes - if set as __'key cookies'__.

Secondly, if no __'profile mode cookies'__ are set for that domain, all domain cookies will be protected from removal by the other 'operating modes'. This allows you to quickly __'protect' domain cookies__, without then need to set any __'PROFILE'__ mode cookies. If this mode is used, some or all cookies can still be __'flagged'__ on demand.

'Profile mode' will allow you to be logged in into a service or website if configured accordingly, but also allowing __'GLOBAL'__ or __'AUTO FLAG'__ to remove cookies, which are undesired or simply not required to use the website.
__'PROFILE'__ mode can be enabled at the very top of the main window, by clicking on __'PROFILE'__.

In case you want to know more about, how to set __'profile mode cookies'__ please refer to __'Basic usage'__ mentioned earlier in this help to find out more.


***
### FlagCookies __'PREFERENCES'__:
#### __'Action log'__, __'profile cookies'__ and __'settings storage'__


***
### FlagCookies __'PREFERENCES'__

The __'PREFERENCES' view__ is reachable at the very right bottom of FlagCookies.

It contains three main areas:

1) The __'Actions log'__ - where events and actions of FlagCookies are shown

2) The __'Domain settings'__ - where you can clear the current domain settings or manage __'profile cookies'__ for the current domain

3) The __'Add-on settings'__ - where you can enable or disable browser notifications or clear all add-on settings

A description this areas follows along, but you can also receive more information if you hover over title of the area on the left.


***
#### __'Actions log'__

The __'Actions log'__ provides you with a list of events on what FlagCookies was doing, for example if cookies were removed and on which action.
This could be 'Global flag deleted cookie 'name of cookie' on 'load' for domain 'http(s)://domain.net'

There are also other events for cookies, like: __'Permitted'__ or deleted by __'auto flag'__ mode.

In case you __'DELETE DOMAIN SETTINGS'__ or __'DELETE ALL STORED SETTINGS'__, you will also see a message inside the __'Actions log'__.


***
#### __'Domain settings'__

The __'Domain settings'__ enables you to clear the current active domain cookie settings you are currently viewing and manage the __'LOGGED IN PROFILE' cookies__.

In order to clear the domain settings, you need to click on the button __'Confirm clearing'__ and then hit __'DELETE DOMAIN SETTINGS'__.

__'LOGGED IN PROFILE'__ is the place, where you can remove __'profile cookies'__, meaning cookies you are about to use if __'PROFILE' mode__ is enabled, at any time - even so they are currently not visible in the 'COOKIES' view.
The cookies are listed with the name and a __'dumpster icon'__. If you want to remove the __'profile cookie'__, simply click on the 'dumpster icon' and it will be removed and its stated reverts to either __'Unhandled'__ or __'Auto flagged'__ in case __'GLOBAL' mode__ or __'AUTO FLAG' mode__ is enabled.


***
#### __'Add-on settings'__

The __'Add-on settings'__ allows to enable or disable browser __'notifications'__ of Flag Cookies and to remove all FlagCookies settings and domain settings from the browsers storage.

__'Display notifications'__ if enabled, will show __'browser notifications'__ when Flag Cookies removes cookies while browsing. If it's state is 'checked', notifications will be shown when cookies are being removed with amount, domain name and context name.

In order to clear the FlagCookies settings, you need to click on the button __'Confirm clearing'__ and then hit __'DELETE ALL STORED SETTINGS'__.
