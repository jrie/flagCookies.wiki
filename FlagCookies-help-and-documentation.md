## FlagCookies help

### NOTE: This help is work in progress and only contains basic usage at the moment.

#### General information

FlagCookies does distinguish between http(s)://domain.com [domain] and http(s)://subdomain.domain.com [subdomain]. This means, every setting you apply to [domain] is **not** automatically applied to [subdomain] or in the opposite direction.
In particular this affects **'PROFILE'** mode, **'profile mode cookies'** and the **'AUTO FLAG'** mode. **'GLOBAL'** mode instead is applied to all and every domain when active/turned on.
Cookies are in general handled by FlagCookies on a website request, so if you load the webpage or while browsing it - it's applying your current cookie settings for the particular domain.

**At every time, you see at the top of the main window:**
1) The [domain] and or [subdomain] name FlagCookies detected and is active for.
2) The active 'container group' or 'context name' FlagCookies operates on and in which context it's settings apply to and are stored in.

**Note:**
The **'container group'** or **'context name'** will be explained later.


#### How it works

When you surf the web, FlagCookies tries to detect every cookie [domain] or [subdomain] is storing in your browser. In addition to this, any third-party cookies, for example from a possible tracking webpage or another domain the webpage loads information from, is detected and displayed in the **'COOKIES'** view.

The **'COOKIES'** view, which is active by default when you open FlagCookies, is the main place where you can control what to do with the cookies, more on this later.
You also can reach the cookies view at above center of the FlagCookies window, at every time, clicking on the labeled button **'COOKIES'**, the one with the cookie in front of it!


*** 
### What you see there in the 'main views' (COOKIES, FLAGGED, PERMITTED)

**What you will see in general?**
If the website you are viewing uses no cookies or no cookies are detected, you see a message:
**'No active cookies for domain, you might need to reload the tab'** - which means the website does not use any cookies or you need to reload the tab one time in order for FlagCookies to detect the website cookies, if any are present.

Second option, you will see a list of the cookies.
Those are displayed by **'name'** and secondly by **'value'** so you know what information might be stored on your computer by the website using cookies.
Every **'main view'** will display this two basic cookie information, so you always see: the name, the value of the cookie.
Please note, **'COOKIES'** as main view has a lot more controls, **'FLAGGED'** and **'PERMITTED'** in the center, always at hand - are empty by default as this are explicitly flagged or permitted cookies by yourself.
Don't be confused what all this means, it will be clear once the **'COOKIES'** view is explained in more detail.


*** 
### Basic usage
#### The **'COOKIES'** button and view

If cookies are detected, this might need a webpage reload in some cases, FlagCookies will list all detected domain cookies the main cookie view.
Thats the default view which opens, when you open FlagCookies using the toolbar icon. But you can reach it any time, at the very top of the window by clicking on the **'COOKIES'** button, like the **'HELP'** and **'FLAGGED'** and **'PERMITTED'** views.

**What you see in the main view, from left to right**
You see the **'cookie flag'** switch for the cookie
Secondly, you see the cookie name and below the value of the cookie, how it's stored in your browser.
On the very right, you see a **'key icon'**

**What does this mean?**
The **'cookie flag'** switch
The cookie flag, by default for every cookie, is set to **'Unhandled'**. This means, there is no action taken by FlagCookies on this cookie at this moment. There is also a information provided, if you hover the mouse over the switch, which gives you more information about it's current state inside FlagCookies.

If you click on it once, it will turn to **'Flagged'**.
**'Flagged'** basically tells FlagCookies: If you encounter this cookie at this domain.com or sub.domain.com website, remove/delete it, if present.
You can hover your mouse over the switch to receive more help and information.

If you click it once more, it will turn to **'Permitted'**.
**'Permitted'** simply tells FlagCookies, allow this cookie for this domain. This cookie will not be removed by **'GLOBAL'** or **'AUTO FLAG'** modes. More about the **'operating modes'** afterwards.

Following up, the **'key icon'**:
The **'key icon'** enables you to configure **'profile mode cookies'**.
If you click on it, the button color changes and displays that the cookie is set as profile cookie. This tells FlagCookies to 'protect' this cookie from beeing deleted by **'GLOBAL'** or **'AUTO FLAG'** mode.
This is basically the key if you want to have random cookies removed, but keeping the cookies which are required to use a website or while having a account in a service.
But it's to remember when setting 'profile mode cookies' - **'PROFILE'**, at the very top of the the window, has to be enabled in order to apply this 'protection' to the cookies.

You might wonder why **'PROFILE'** has to be enabled, simply put:
You can direclty control if you want to allow a **'profile mode cookie'** by enabling **'PROFILE'** mode. If you are not logged into the account or service anymore, you can deactivate 'PROFILE' so cookies can be removed by **'GLOBAL'** or **'AUTO FLAG'** mode.

If you change your mind and you want to remove the **'profile mode cookie'**, you can do so using the **'COOKIES'** view, if the cookie is currently active **or** by visitng the **'PREFERENCES'** and click the **'dumpster' icon** for the particular cookie in the area **'LOGGED IN PROFILE'** at any time.

With **'flag swtich'** and the **'key icon'** for **'profile mode cookies'**, you can control the basics, of what FlagCookies is capable of doing.

**Please note:**
You can get more information about the present cookie flag, if you hover over the **'cookie flag'** switch/button and even more information if you hover the mouse over the **'Flag legend'** and the corresponding icon/name **'Unhandled'**, **'Flagged'** and **'Permitted'**, **'Auto flagged'** at the very bottom of FlagCookies main window at any time.
For the sake of completeness **'Auto flagged'** state is used by **'GLOBAL'** and **'AUTO FLAG'** mode.

**And most important:**
Those 'basic' settings won't break anything badly. But you might refer to the **'Troubleshooting'** section later on. [Note: The troubleshooting section is work in progress.]
If a cookie is deleted by FlagCookies if its state is set to **'Flagged'**. The website will try to set the cookie again and storing it again in your browser, this is most likely the case.
If you think you made a mistake by **'flagging'** a cookie, but it's not shown in the **'COOKIES'** view to change it settings, you always can go to **'PREFERENCES'** and **'DELETE DOMAIN SETTINGS'**, which will remove all cookie settings for this domain you are currently viewing.
In any  case, if you think you cannot undo a custom setting, you can go to **'PREFERENCES'** and **'DELETE ALL STORED SETTINGS'** of FlagCookies. Please note, this removes all cookie settings and stored data!


*** 
#### The **'FLAGGED'** and **'PERMITTED'** buttons and views

Those views are almost indentical to each other.
Both views are by default empty, but if you **'Flagged'** a cookie, it's displayed in the **'FLAGGED'** view and if you **'Permitted'** a cookie, it's shown in the **'PERMITTED'** view.
They show a button and the cookie name and value.
If you click the button, the cookie state becomes removed and resets, meaning: If it's state is **'Flagged'**, it turns to **'Unhandled'** or in case **'GLOBAL'** or **'ATUO FLAG'** is enabled, the cookies state is set to **'Auto flagged'**, the same goes for the **'PERMITTED'** view and **'permitted'** cookies which turn either to **'Unhandled'** or **'Auto flagged'**.
It's a shorthand, if a website does set a lot of cookies and many custom settings are applied to.


*** 
### Operating modes
#### **'GLOBAL'** mode

**'GLOBAL'** mode works on all domains and is, most likely, the most often used **'protection'** mode against tracking by cookies in general as it flags every cookie by default, for every domain encountered.
For example, when surfing the web and you dont know if a website might use tracking cookies or any other third party website beeing loaded, having **'Global'** activated will automatically remove every cookie FlagCookies detects, if the cookie is not explicity **'Permitted'**, set as **'profile  mode cookie'** or the domain has activated **'PROFILE'** mode without any profile mode cookies.
You can activate or deactivate it at any time, using the button **'GLOBAL'** button at the very top of the main window.


*** 
#### **'AUTO FLAG'** mode

**'AUTO FLAG'** mode is very similiar to **'GLOBAL'** mode. The main difference is, its only working on the particular domain.
Basically it will remove all discovered cookies for http(s)://domain.com **or** http(s)://subdomain.domain.com - **only**, not other domains like **'GLOBAL'** mode does.
**Please note:** Third party cookies, which are cross-loaded from this website or domain, are still removed by this mode.


*** 
#### **'PROFILE'** mode

**'PROFILE'** mode itself has two key functionalities:
Firstly, if you enable **'profile mode cookies'**, **'PROFILE' mode** will protect those cookies from removal by 'Flagged' state, 'GLOBAL' and 'AUTO FLAG' modes.

Secondly, if no 'profile mode cookies' are set for that domain, all domain cookies will be protected from removal by the other 'operating modes'.
This allows you to quickly 'protect' domain cookies, without then need to set any cookie as 'profile mode' cookie.

'Profile mode' will allow you to be logged in into a service or website if configured accordingly, but also allowing 'GLOBAL' or 'AUTO FLAG' to remove cookies, which are undesired or simply not required to use the website.
**'PROFILE'** mode can be enabled at the very top of the main window, by clicking on **'PROFILE'**.

In case you want to know more about, how to set **'profile mode cookies'** please refer to **'Basic usage'** mentioned earlier in this help to find out more.

The **'container group'** or **'context name'** will be explained later.

#### How it works

When you surf the web, FlagCookies tries to detect every cookie [domain] or [subdomain] is storing in your browser. In addition to this, any third-party cookies, for example from a possible tracking webpage or another domain the webpage loads information from, is detected and displayed in the **'COOKIES'** view,

The **'COOKIES'** view, which is active by default when you open FlagCookies, is the main place where you can control what to do with the cookies, more on this later.
You also can reach the cookies view at above center of the FlagCookies window, at every time, clicking on the labeled button **'COOKIES'**, the one with the cookie in front of it!

***
### What you see there in the 'main views' (COOKIES, FLAGGED, PERMITTED)

**What you will see in general?**
If the website you are viewing uses no cookies or no cookies are detected, you see a message:
**'No active cookies for domain, you might need to reload the tab'** - which means the website does not use any cookies or you need to reload the tab one time in order for FlagCookies to detect the website cookies, if any are present.
Second option, you will see a list of the cookies.
Those are displayed by 'name' and secondly by 'value' so you know what information might be stored on your computer by the website using cookies.
Every 'main view', or button, will display this basic cookies information, so you always see: the name, the value of the cookie.
Please note, **'COOKIES'** as main view has a lot more controls, **'FLAGGED'** and **'PERMITTED'** in the center, always at hand - are empty by default as this are explicitly flagged or permitted cookies by yourself.
Don't be confused what all this means, it will be clear once the **'COOKIES'** view is explained in more detail.


***
### Basic usage
#### The **'COOKIES'** button and view

If cookies are detected, this might need a webpage reload in some cases, FlagCookies will list all detected domain cookies the main cookie view.
Thats the default view which opens, when you open FlagCookies using the toolbar icon. But you can reach it any time, at the very top of the window by clicking on the **'COOKIES'** button, like the **'HELP'** and **'FLAGGED'** and **'PERMITTED'** views.

**What you see in the main view, from left to right**
You see the **'cookie flag'** switch for the cookie
Secondly, you see the cookie name and below the value of the cookie, how it's stored in your browser.
On the very right, you see a **'key icon'**

**What does this mean?**
The **'cookie flag'** switch
The cookie flag, by default for every cookie, is set to **'Unhandled'**. This means, there is no action taken by FlagCookies on this cookie at this moment. There is also a information provided, if you hover the mouse over the switch, which gives you more information about it's current state inside FlagCookies.

If you click on it once, it will turn to **'Flagged'**.
**'Flagged'** basically tells FlagCookies: If you encounter this cookie at this domain.com or sub.domain.com website, remove/delete it, if present.
You can hover your mouse over the switch to receive more help and information.

If you click it once more, it will turn to **'Permitted'**.
**'Permitted'** simply tells FlagCookies, allow this cookie for this domain. This cookie will not be removed by **'GLOBAL'** or **'AUTO FLAG'** modes. More about the **'operating modes'** afterwards.

Following up, the **'key icon'**:
The **'key icon'** enables you to configure **'profile mode cookies'**.
If you click on it, the button color changes and displays that the cookie is set as profile cookie. This tells FlagCookies to 'protect' this cookie from beeing deleted by **'GLOBAL'** or **'AUTO FLAG'** mode.
This is basically the key if you want to have random cookies removed, but keeping the cookies which are required to use a website or while having a account in a service.
But it's to remember when setting 'profile mode cookies' - **'PROFILE'**, at the very top of the the window, has to be enabled in order to apply this 'protection' to the cookies.

You might wonder why **'PROFILE'** has to be enabled, simply put:
You can direclty control if you want to allow a 'profile mode cookie' by enabling 'profile' mode or deactiving it, so cookies can be removed by 'GLOBAL' or 'AUTO FLAG' mode, while you are not logged in in a account on a website at the very moment.

If you change your mind and you want to remove the **'profile mode cookie'**, you can do so using the **'COOKIES'** view, if the cookie is currently active **or** by visitng the **'PREFERENCES'** and click the **'dumpster' icon** for the particular cookie in the area **'LOGGED IN PROFILE'** at any time.

With 'flag swtich' and the 'key icon' for 'profile mode cookies', you can control the basics, of what FlagCookies is capable of doing.

**Please note:**
You can get more information about the present cookie flag, if you hover over the **'cookie flag'** switch/button and even more information if you hover the mouse over the **'Flag legend'** and the corresponding icon/name **'Unhandled'**, **'Flagged'** and **'Permitted'**, **'Auto flagged'** at the very bottom of FlagCookies main window at any time.
For the sake of completeness **'Auto flagged'** state is used by **'GLOBAL'** and **'AUTO FLAG'** mode.

**And most important:**
Those 'basic' settings won't break anything badly. But you might refer to the **'Troubleshooting'** section later on. [Note: The troubleshooting section is work in progress.]
If a cookie is deleted by FlagCookies if its state is set to **'Flagged'**. The website will try to set the cookie again and storing it again in your browser, this is most likely the case.
If you think you made a mistake by **'flagging'** a cookie, but it's not shown in the **'COOKIES'** view to change it settings, you always can go to **'PREFERENCES'** and **'DELETE DOMAIN SETTINGS'**, which will remove all cookie settings for this domain you are currently viewing.
In any  case, if you think you cannot undo a custom setting, you can go to **'PREFERENCES'** and **'DELETE ALL STORED SETTINGS'** of FlagCookies. Please note, this removes all cookie settings and stored data!


#### The **'FLAGGED'** and **'PERMITTED'** buttons and views

Those views are almost indentical to each other.
Both views are by default empty, but if you **'Flagged'** a cookie, it's displayed in the **'FLAGGED'** view and if you **'Permitted'** a cookie, it's shown in the **'PERMITTED'** view.
They show a button and the cookie name and value.

If you click the button, the cookie state becomes removed and resets, meaning: If its 'Flagged', it turns 'Unhandled' or in case 'GLOBAL' or 'ATUO FLAG' is enabled, the cookie is 'Auto flagged', the same goes for the 'Permitted' view and cookie buttons.
It's a shorthand, if a website does set a lot of cookies and many custom settings are applied, to filter through the states cookies can be set to.


***
### Operating modes
#### **'GLOBAL'** mode

**'GLOBAL'** mode works on all domains and is, most likely, the most often used 'protection' mode against tracking by cookies in general as it flags every cookie by default, for every domain encountered.
For example, when surfing the web and you dont know if a website might use tracking cookies or any other third party website beeing loaded, having **'Global'** activated will automatically remove every cookie FlagCookies detects, if the cookie is not explicity **'Permitted'**, set as **'profile  mode cookie'** or the domain has activated **'PROFILE'** mode without any profile mode cookies.
You can activate or deactivate it at any time, using the button 'GLOBAL' at the very top of the main window.

***
#### **'AUTO FLAG'** mode

**'AUTO FLAG'** mode is very similiar to **'GLOBAL'** mode. The main difference is, its only working on the particular domain.
Basically it will remove all discovered cookies for http(s)://subdomain.domain.com **or** http(s)://domain.com - only.
**Please note:** Third party cookies, which are cross-loaded from this website or domain, are still removed by this mode.

***
#### **'PROFILE'** mode

**'PROFILE'** mode itself has two key functionalities:
Firstly, if you enable **'profile mode cookies'**, **'PROFILE' mode** will protect those cookies from removal by 'Flagged' state, 'GLOBAL' and 'AUTO FLAG' modes.

Secondly, if no 'profile mode cookies' are set for that domain, all domain cookies will be protected from removal by the other 'operating modes'.
This allows you to quickly 'protect' domain cookies, without then need to set any cookie as 'profile mode' cookie.

'Profile mode' will allow you to be logged in into a service or website if configured accordingly, but also allowing **'GLOBAL'** or **'AUTO FLAG'** to remove cookies, which are undesired or simply not required to use the website.
**'PROFILE'** mode can be enabled at the very top of the main window, by clicking on **'PROFILE'**.

In case you want to know more about, how to set **'profile mode cookies'** please refer to **'Basic usage'** mentioned earlier to find out more.