# 2017-10-26
* Stylistic tweak and backend updates for AnswerBase (ENG-8317, ENG-8288)

# 2017-10-24
* Improve UX on back arrow in the end-user tool (ENG-8298)
* Fix initial message transfer for SnapEngage live chat integration (ENG-8311)

# 2017-10-18
* Fix for missing live chat button with the FreshDesk live chat integration

# 2017-10-17
* Almost all of AnswerDash end-user experience now leveraging the new AI-powered Answer Agent system (ENG-8292 ENG-8258)
* Search Autosuggest released, upgrading UX and analytics around search (ENG-8211, ENG-8210, ENG-8262, ENG-8213, ENG-8275, ENG-8261)
* Highly visible back arrow in the AnswerHub
* New Freshdesk live chat integration (ENG-8241)
* Add initial message support to SnapEngage integration (ENG-8172)
* Fixed positioning on question mark in mobile circle help button (ENG-8004)
* Improved back navigation UX (ENG-8256, ENG-8249)

# 2017-09-19
* Minor bug fixes and enhancements

# 2017-09-15
* Ability to enable/disable live chat on individual Pages now provided in Site Settings > Live chat and in Pages
* Exclude unassigned question groups from search (ENG-8179)
* Make mobile usage more clear in analytics reports

# 2017-08-18
* In the new Dashboard, only show Ticket Volume and Live Chat volume cards for customers who receive support tickets and live chat (ENG-8231)

# 2017-08-14
* Clicking or touching Q&A now slides to a dedicated answer screen, instead of the old expand/collapse accordion UI (ENG-8180)
* New Dashboard analytics released, replacing the old Dashboard in customer tools
* Minor enhancements around Q&A selection (ENG-8217)

# 2017-07-21
* Remove Content Gaps from Analytics, now superceded by Trending Topics (ENG-8199)
* Fix Olark live chat availability issue impacting certain customers (ENG-8148)

# 2017-07-19
* Removed the obsolete "Review" column from the Q&A tab in customer tools (ENG-8154)

# 2017-07-18
* Improve UX for warnings in Q&A content review tool (ENG-8154)
* Disable problematic spell checker tool in Q&A content review (ENG-8154)
* Improve backend analytics handling of deleted Q&A (ENG-7882)

# 2017-07-11
* Minor adjustment to Q&A header height in the hub (ENG-8153)
* Enable internal testing of AI-powered Answer Agent from the end-user tool in production (ENG-8136)
* Technical backend efficiency improvement with conversion event logging for A/B testing (ENG-8159)

# 2017-06-29
* Default new Pages to "No new questions (don't show the button)"
* Adjust inline popup spacing for both newQuestionForm and liveChatForm ENG-7974
* Add new style customizations: Hub body text color and bold/unbold header text (ENG-8110, ENG-8111)
* Remove triangles preceding questions in the hub, and other design refinements (ENG-8103, ENG-8133, ENG-8135, ENG-8145, ENG-8149, ENG-8091)
* Keep "Powered by" in English across all locales (ENG-8119)
* Improve special character handling in custom label fields (ENG-8109)
* Soften background color of Q&A on hover (ENG-8099)
* More intuitive icon for popping out answers (ENG-7974)
* Improve analytics tracking of AnswerDash usage (ENG-8061)
* Other minor bug fixes and enhancements (ENG-8061)

# 2017-06-19
* Improve Spanish translation of helpfulness button (ENG-8108)
* Remove option to unsync Q&A in a knowledge base integration, as it makes things difficult to reason about (ENG-7885)
* Adjust the font size in the Suggested Questions dropdown (ENG-8031)
* In Trending Topics, better handle the case when there are no related topics
* Minor enhancement to location filter in Trending Topics (ENG-8102)

# 2017-06-13
* Multiple topic selection feature, minor design refinements in Trending Topics (ENG-8031)
* Enhancements around pure deflection AnswerDash for A/B testing (ENG-7992)
* Minor enhancements around question visibility (ENG-8093)

# 2017-06-07
* Minor enhancements for knowledge base synchronization

# 2017-06-05
* Minor enhancement, part 2 (ENG-8063)

# 2017-06-02
* Minor enhancement, part 1 (ENG-8063)

# 2017-05-31
* Introduce JavaScript API function `AnswerDash.base.open()` for opening the AnswerBase programmatically (ENG-8027)
* Restore A/B testing functionality that was temporarily offline for maintenance (ENG-7326)

# 2017-05-31
* Refine spacing in the pure deflection version of AnswerDash (ENG-7991)
* Decode HTML special characters in emails generated when user submits a question (ENG-6798)
* Allow more kinds of domains for a site's base URL (ENG-8047)
* Other minor bug fixes and enhancements (ENG-8063)

# 2017-05-23
* Make exclude-visitor mechanism in A/B testing more flexible (ENG-8033)
* Other minor bug fixes and enhancements (ENG-8049, ENG-8035)

# 2017-05-18
* Improve analytics tracking on user question submission (ENG-7925)
* Begin leveraging the new AI-powered Answer Agent from the end-user tool (ENG-8030)
* Improve usability of live chat enable/disable switch in Site Settings (ENG-7999) 
* Tweak language in Trending Topics legend text (ENG-7961)
* Fix error with Bold Chat integration's pre-chat fields (ENG-8024)
* Other minor bug fixes and enhancements (ENG-8011, ENG-8006, ENG-7350)

# 2017-05-06
* Reduce size of the AnswerDash script back to ~45KB, after a recent change inadvertently increased it (ENG-7920)
* Other minor bug fixes and enhancements 

# 2017-05-02
* Release the Trending Topics drilldown to customers (ENG-7894)
* New ability to convert Suggested Questions into published questions or delete them in the Trending Topics drilldown (ENG-7960, ENG-7951)
* Remove confusing snippet status indicator from site launch switch (ENG-7909)
* Other minor bug fixes and enhancements 

# 2017-04-26
* Improve response time for opening the AnswerHub (ENG-7910)
* Fix glitch with "Circle button on/off" switch in Site Settings > Style (ENG-7942)
* Fix bugs with locales in Trending Topics (ENG-7940, ENG-7946)
* Fix bug with location filter in Trending Topics (ENG-7908)
* Other minor bug fixes and enhancements (ENG-7863, ENG-7916, ENG-7940)

# 2017-04-17
* Fix bug with LiveChat integration affecting some customers (ENG-7713)
* More switch design enhancements in customer tools (ENG-7775)
* Various design enhancements for Trending Topics (ENG-7806, ENG-7874, ENG-7892, ENG-7921, ENG-7874, ENG-7907)

# 2017-04-11
* On LiveChat integration, cover a rare load timing issue affecting AnswerDash chat availability (ENG-7713)
* Upgrade charts and graphs on the Dashboard to use Chart.js version 2 (ENG-7892)
* New launch switch design in customer tools (ENG-7775)

# 2017-03-30
* Minor bug fixes and enhancements (ENG-7863, ENG-6200)

# 2017-03-29
* Minor bug fixes and enhancements (ENG-7863, ENG-7865)

# 2017-03-25
* Backend enhancements updates (ENG-7840)
* Japanese and Korean language support improvements (ENG-7851, ENG-7125)

# 2017-03-16
* Turn on Trending Topics for all new customers
* Fixed the required_error locale issue.
* Update Zopim live chat integration instructions (ENG-7814)
* Backend enhancements for Salesforce integration (ENG-7833)

# 2017-03-10
* Added core support for Chinese language (ENG-7125)
* Fix live chat availability for certain customers using our LiveChat integration (ENG-7713)
* Testing upgrades and minor bug fixes

# 2017-03-03
* Updated Zopim live chat integration instructions
* Simplify zopim integration for multiple sites with 1 account (ENG-7814)
* Minor bug fixes (ENG-7812, ENG-7627)

# 2017-03-01
* Adjusted circle button shadow and centered question mark. ENG-7808

# 2017-02-25
* Allow hyphens in Zendesk and Freshdesk domains (ENG-7799)
* Added better logic for button/hub toggling - circle help button ticket ENG-7228
* Fix links in release notes

# 2017-02-23
* New circular help button design now available as an alternative to the tab design. (ENG-7228) [Visit style settings](https://tools.answerdash.com/settings?name=style) to try it out!
* For a cleaner look, hide triangle on expanded hub's tab; hide tab on the expanded hub altogether when object search is disabled (ENG-7235)
* Trending Topics UI refinements and security update (ENG-7774, ENG-7759)
* Improve app states to accept URL-encoded strings (ENG-7129)
* Fix phantom floating tab bug that haunted hub visibility API users (ENG-7653)
* Minor bug fixes and other enhancements (ENG-7786, ENG-7228, ENG-7726, ENG-7765)

# 2017-02-13
* Minor improvements to Trending Topics (ENG-7760, ENG-7617)

# 2017-02-10
* Trending Topics preview release to key customers. (ENG-7617, ENG-7617)
* Minor bug fixes and other enhancements (ENG-7722, ENG-7747, ENG-7709)

# 2017-01-28
* Fix bug appearing in Firefox

# 2017-01-26
* New live chat integration with InContact! (ENG-7456) [Visit live chat settings](https://tools.answerdash.com/settings?name=livechat) to integrate AnswerDash with your InContact live chat.
* Remove horizontal line appearing under search bar on iOS devices (ENG-7593)

# 2017-01-24
* Fix whitespace bug on the embedded hub (for native mobile AnswerDash)
* Enhancements to backend NLP service (ENG-7697, ENG-7640, ENG-7640)
* Release NLP language support for Romanian (ENG-7675)
* Add backend search support for Latvian and Lithuanian (ENG-7679)

# 2017-01-14
* Fix bug on iOS when a user touches the search bar (ENG-7526)
* Make search bar on iOS look consistent with other platforms(ENG-7528)
* Testing infrastructure improvements (ENG-7615, ENG-6381, ENG-7324)

# 2017-01-06
* Add x-button so users can more easily close AnswerDash after finding their answer (ENG-6381)
* Hide search bar on views where end-users might be confused by its presence such as the New Question and Live Chat forms (ENG-7352)
* Include a clear search button in the search bar on iOS, a feature we already had on other mobile platforms (ENG-7069, ENG-7631)
* Hide Object Search settings in Customer Tools, as we're planning a major redesign of this feature (ENG-7370)
* AnswerDash uptime monitoring added to testing infrastructure (ENG-7615)
* Database maintenance and miscellaneous updates/improvements (ENG-7370, ENG-7618)

# 2016-12-19
* Use AnswerDash logo and nicer font in "Powered by AnswerDash" (ENG-7253)
* Make AnswerDash size more responsive to different mobile device sizes (ENG-7527)
* Match Submit button color on New Question form to other buttons in AnswerDash (ENG-7302)
* Change maximum font size setting to 15 for non-whitelabeled customers (ENG-7557)
* Update Salesforce integration logos in Customer Tools (ENG-7556)
* Testing infrastructure updates

# 2016-12-08
* Fixed text readability in object search for customers with dark background color style settings (ENG-7548)

# 2016-12-03
* Improvements around automated test converage

# 2016-11-30
* AnswerBot can now use question groups or dynamically-generated categories (ENG-7370)

# 2016-11-22
* Improvement in backend efficiency for analytics computations (ENG-7490)
* Add instructions for common live chat integration issues

# 2016-11-16
* Improvements around automated test converage

# 2016-11-15
* Technical enhancements around chatbot analytics tracking
* Other minor enhancements (ENG-7496)

# 2016-11-13
* Another fix related to select dropdown UX on iPad using the native mobile SDK (ENG-7482)

# 2016-11-12
* Enable global text search by default for new customers
* Technical enhancements around chatbot analytics tracking
* Improvements to select dropdown UX on iPad using the native mobile SDK (ENG-7482)

# 2016-11-07
* Technical backend enhancement relating to page-view tracking

# 2016-11-05
* Improvements to select dropdown UX in iOS mobile SDK (ENG-7482)

# 2016-10-30
* Minor bug fixes and enhancements (ENG-7410)

# 2016-10-28
* For new customer, disables object search and AnswerBase by default (ENG-7236, ENG-7237)
* Security and maintenance updates (ENG-7356)
* For mobile native web browser, only show 3 Popular Questions, and reduce the hub size to half screen (ENG-7238)
* Uppercase button text in the end-user tool (ENG-7234)
* Removed icons from end-user tool buttons (ENG-7232)
* Changed default question button text to 'Submit a question' (ENG-7231)
* Changed AnswerBase link text to "See more questions..." (ENG-7239)

# 2016-10-20
* Removed end-user tool dependency on pageviews and answerviews tables 
* Created new database tables and API routes for bot-related settings and logging
* Security and maintenance updates (ENG-7356)

# 2016-10-10
* Infer site hierarchy from on-page signals to determine appState (ENG-7399)
* Security and maintenance updates (ENG-7356)

# 2016-09-30
* Fix bugs in AnswerBase on Safari and IE (ENG-7327)
* Security and maintenance updates (ENG-7356)
* Update contact info screenshots in Customer Tools
* Update branding colors and logo in Zendesk App
* Fix bugs in end-user tool for IE9 and IE10

# 2016-09-26
* Updated Customer Tools with new branding, including colors and logo
* Various UI and UX improvements in Customer Tools
* Fixed AnswerBase display bug on Firefox
* Security and maintenance updates (ENG-7356)

# 2016-09-14
* Hide the search bar on the new question form, live chat form and contact info screen in the end-user tool. This is on web, not mobile. (ENG-7324) 
* Small usability improvement for dropdown menus in native Android apps integrating AnswerDash. (ENG-7331)

# 2016-09-12
* To set up an A/B test, direct customers to contact AnswerDash support (ENG-7328)
* Update street address and remove phone number in account confirmation email and other DashMail emails

# 2016-09-08
* Fixing a bug in Chrome where AnswerBase didn’t display any question groups or questions (ENG-7327)

# 2016-09-06
* Removing several unwanted tooltips from the end-user tool and their corresponding custom labels in Customer Tools (ENG-6873)
* Updating color on live chat disabled button (ENG-7233)
* Thin, rounded border on AnswerBase windows (ENG-7309)
* Fixed the horizontal scroll bug in the end-user tool

# 2016-08-29
* Support for customers using the Zendesk Embeddable (aka “Web Widget”) for Zopim live chat who want us to front end their live chat.
* Full-width search underneath the "Popular Questions" label (ENG-7226)
* Thin, modern border around the AnswerHub and pop-out answers, and removal of the `frameSize` style setting (ENG-7224) 
* Make Lato the new default font (ENG-7225) 
* Update default colors for the new AnswerDash brand (ENG-7250) 
* Keep paying customers using defaults on the old default colors

# 2016-08-16
* Update to AnswerDash Snippet FAQ (ENG-6852)

# 2016-08-05
* (ENG-7170) Added support for app states for a flexibility to show different question groups in the same page
* Customers can update their credit card without a Stripe plan

# 2016-07-11
* Fixing the date axis in the A/B test results graph being shifted one day (ENG-7048)
* For mobile web (native) experience, set input field for email address to launch keyboard in email mode on touch

# 2016-06-29
* Added basic app state support for the upcoming AnswerDash native mobile SDKs on iOS and Android (ENG-7038)

# 2016-06-27
* Fixing issue with missing AnswerBase link when max questions to show is set to 10 (ENG-7047)

# 2016-06-21
* Fixing cross-domain iFrame issue with IE11 and Edge browsers affecting spothero.com (ENG-7026)

# 2016-06-20
* Fixing loading animation for question searches for Chrome (ENG-7024)
* Fixing internal API call to record end-user tool interaction (ENG-7027)

# 2016-06-16
* Remove Question Views charts from Dashboard view (ENG-6997)

# 2016-06-14
* The count bubble has been removed from the tab (ENG-6874)
* When dragging a question group, the other question group box now has visual feedback that it's the target. (ENG-6956)
* Fixed a bug where setting a Page to "None" (no new questions) wasn’t displaying correctly. (ENG-6985)

# 2016-06-06
* Major UI update for [Pages](https://tools.answerdash.com/app/pages). The new Pages is much cleaner. It also introduces the first prominent drag-and-drop interface to appear in AnswerDash. Check out Question Groups in the new Pages.

# 2016-04-29
* Significantly updated the UI and Fonts. We have a new left side navigation that allows us to much better organize content. 
* Profile and subscription info has been moved to the top right to be more consistent.
* Added an "at a glance" dashboard to replace the old one. The previous dashboard is still there, just under "Analytics"

# 2016-04-05
* Added Spanish language support for the Tab. Any site using the default locale scheme (inspecting the html "lang" attribute) that has any "es" or "es-*" lang attribute will now show our default "es" labels.  Alternatively, if a customer is using custom locale mappings and have any urls set to an "es" locale, the Spanish labels will show there, as well.  If customers have set up any custom labels for an "es" or "es-*" locale, those will take precedence over the new Spanish defaults.

# 2016-03-30
* Removed archived Q&A from the "Question Groups" page. They can be unarchived from the Q&A page.

# 2015-11-06
* Released AnswerMarks. AnswerMarks are fully customizable visual targets, by default circles with question marks in them, that give users a place to click to find more information about page objects. See our [Using AnswerMarks Guide](http://www.answerdash.com/hubfs/Learning_Resources/AnswerMarks_HOWTO.pdf) for more detail.

# 2015-10-13
* Added a new browse mode to the search experience we're calling the AnswerBase. When enabled, the "See more" link in the popular questions list becomes a "See all questions..." link that activates a full-page window showing all of the questions available on the page, organized by question groups, and using the name of the question groups. To enable the AnswerBase, first check your question groups and question group names to make sure they're suitable as headers, then find the "AnswerBase" settings and click "On".

# 2015-09-23
* Added this release notes page.
* Added the ability to add and remove pages from the question groups settings.

# 2015-09-21
* Administrators can now adjust the vertical offset of the Answer Tab up and down (20-80%, default 50%).
* An end-user tool click in page whitespace now dismisses the Answer Hub.

# 2015-09-18
* Zendesk Tickets may now be synced via API rather than email.
* Content Gap Analytics now show actual counts rather than (10+) where there are more than 10.
* Pages and Question Groups have been moved from the Settings page to their own pages.
* Improved usability managing Pages and Question Groups.

# 2014-12-16
* New dashboard! As you can see, we have a new dashboard design, as well as some handy new analytics about top pages and the top Q&A on each top page.

# 2014-11-19
* Zendesk Help Center integration! You can now sync Zendesk Help Center articles as AnswerDash Q&A. Check it out in [settings](https://tools.answerdash.com/settings?name=zendesk).

# 2014-10-17
* Length restrictions on new questions: questions must be at least three words and fewer than 500 characters.
* Non-question filtering: by default, any new question that has no question mark will be placed in a separate tab on your moderation page. We won't send an alert about it, but we'll still send it to your support email address.

# 2014-09-26
* Automatic Q&A content review. We've added a handy panel to the moderation page that provides you useful feedback on the quality of your question and answer.

# 2014-09-26
* Analytics date filtering. You can now view arbitrary date ranges of analytics content on the dashboard, including sliding time windows, specific date ranges, and windows after a particular date.

# 2014-09-16
* New settings and setup design! We've redesigned the settings and setup process to be much more streamlined and organized. Let us know what you think!

# 2014-08-10
* New analytics dashboard! We now show key metrics about AnswerDash usage in a single place. Want more data? Send us a request via the AnswerDash tab and we'll get right on it.

# 2014-07-22
* Live chat integration! We now support [live chat integration](https://tools.answerdash.com/setup?step=livechat), allowing your visitors to launch live chat from AnswerDash.

# 2014-07-15
* Escalate to your ticketing system! You can [specify your support email address](https://tools.answerdash.com/setup?step=support) and we'll properly escalate AnswerDash question to it, separate from our question notification emails.

# 2014-06-20
* Custom topics! You can now add any topic you want to a question, in addition to those we extract automatically. Fine tune your questions to appear exactly where you want them.

# 2014-05-22
* New search. Our new search algorithm does a much better job of finding the relevant topics inside of selections. You also now have much more fine grained control over exactly which topics a question concerns. Whenever AnswerDash finds a topic in a search, it will show all of the questions with that topic.
* New design. We've overhauled the design of the end user search tool, providing frequently asked questions, an easier way to ask new questions, and a much cleaner visual design. We've usability tested this thoroughly and have found it to be a major improvement over the previous design. We hope you like it!
* New moderator tools. We've completely redesigned the moderation tools to be faster, easier to use, and more reliable.
* New dashboard. When you log in, you'll now be directed to a new dashboard full of useful information about your use of AnswerDash, including information about your subscription or free trial, summary analytics, unanswered questions, and setup steps. Expect to see a lot more on this dashboard soon!
* New pricing plans. We now have much simpler pricing plans, based simply on the number of tab clicks that your visitors do in a month. When you go over, service continues as usual, but you won't be able to respond to new questions unless you upgrade or until the end of the monthly cycle.
* Release notes. This page is new too!
