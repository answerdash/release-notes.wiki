***************************************************
*** Bullets needed on new additions below       ***
***************************************************

# 2017-10-26

Stylistic tweak and backend updates for AnswerBase (ENG-8317, ENG-8288)

# 2017-10-24

Improve UX on back arrow in the end-user tool (eng-8298)
Fix initial message transfer for SnapEngage live chat integration (eng-8311)

# 2017-10-18

Fix for missing live chat button with the FreshDesk live chat integration

***************************************************
*** FURTHER NOTES SUMMARIZING NEEDED BELOW HERE ***
***************************************************

# 2017-10-17

Minor bug fixes and enhancements (ENG-8275)
Use regular default param instead of named via destructuring
Merge branch 'eut-bypass-answer-agent-for-questiongroupssearch-eng-8292'
Remove custom code from MOO German Conversion A/B test (ENG-8294)
Merge branch 'freshdesk-livechat-integration-eng-8241' Resolved conflicts
Fix cross-origin issues with Search Autosuggest logging request (ENG-8213)
Pin backbone.paginator version to fix Q&A UI not loading (ENG-8282)
Merge branch 'remove-answer-agent-feature-flag-eng-8258'
Merge branch 'search-autosuggest-handle-unsupported-locales-eng-8275'
Adjusted the placement of question mark on mobile circle button ENG-8004
Merge branch 'comment-out-old-analytics-eng-8276'
One more update on the back arrow ENG-8256
Merge branch 'back-arrow-enhancement-eng-8256'
Merge branch 'preserve-search-when-back-from-qa-eng-8249'
Merge branch 'search-autosuggest-in-answerbase-eng-8261'
Disable Search Autosuggest on embedded hub for iOS (ENG-8262)
Merge branch 'snap-engage-initial-message-transfer-eng-8172'
Fix apparent syntax error
Address eslint errors
Merge pull request #120 from answerdash/search-auto-suggest-ui-eng-8211
Merge pull request #116 from answerdash/prepare-auto-suggest-data-eng-8210

# 2017-09-19

fixing php undefined property errors
(tag: ad-1.5.2017.09.18.1) fixing php warning: for invalid argument supplied for foreach()

# 2017-09-15

Merge branch 'adjust-livechat-for-rise-broadband-eng-8242'
fix syntax error, unexpected 'else' ln. 52
Fix flow errors
Merge pull request #117 from answerdash/livechat-perpage
Merge branch 'exclude-unassigned-question-groups-from-global-text-search-eng-8179'
Turn off unreleased CT2 nav links in dev env
Make embedded hub title tag more descriptive

# 2017-08-18

Merge branch 'analytics-2-conditionally-show-livechat-and-ticket-volume-cards-eng-8231'

# 2017-08-14

Analytics 2: Update ticket and live chat labels for clarity
Merge branch 'analytics-2-more-refinements'
Analytics 2: Take 2 fixing link in Popular Question card
Analytics 2: Fix link in Popular Questions card
Fixed arrow animation for question expansion mode ENG-8217
Merge branch 'question-unexpandable-bug-8217'
Merge branch 'analytics-2-refinements'
Merge pull request #112 from answerdash/analytics-2
Merge branch 'dedicated-answer-screen-eng-8180'

# 2017-07-21

Add Flow type annotations for EUT code to force live chat availability (ENG-8199)
Remove Content Gaps UI (ENG-8199)
Merge branch 'olark-force-24-hour-availability-eng-8148'

# 2017-07-19

Removed the 'Review' column from CT1 Q&A ENG-8154

# 2017-07-18

Changed the color for x-icon and number in contentreview to dark yellow eng-8154
Fix auto correct for questions ENG-8154
Merge branch 'spell-checker-off-for-all-locales-eng-8154'
Merge branch 'soft-delete-question-eng-7882'
Update react-dom to match other react versions

# 2017-07-11

Merge pull request #113 from answerdash/feature-flag-for-new-search-endpoint-eng-8136
Only log conversion click events when an A/B test is active (ENG-8159)
Adjust popout qa view header height so it won't be cut off eng-8153

# 2017-06-29

Quick fix on new question header getting cut off issue ENG-8149
Fix textarea alignment issue in popout question answerOpinionView ENG-8145
Fixed a loophole on logging entryid in page_events on object search ENG-8061
Show the submit a question button view instead of directly showing the newQuestionForm when there's no results for an object search, in order to track page_ev
correctly. ENG-8091
Merge branch 'object-search-position-off-eng-8135'
Change the default of new_question_action to null upon new page creation
Removed outdated variable
update arrow style and animation
Add animation to the new question svg arrows
Added new arrow but could not animate it
Adjust inline popup spacing for both newQuestionForm and liveChatForm ENG-7974
fix left spacing issue in deflection search ENG-8133
Fix the spacing issue of regular search introduced by triangle removal ENG-8133
Fix trending topics topic selector width
Merge branch 'style-settings-for-hub-body-text-color-and-unbolded-header-text-eng-8110-eng-8111'
Fix lint error caused by ENG-8119
Removed powered_by labels from uiStrings file ENG-8119
Remove triangles before questions in enduser tool and adjust spacing ENG-8103
Keep `Powered by` in English for all locales ENG-8119
Merge branch 'custom-label-value-acceptance-issue-eng-8109'
Fix the new popout link and helpfulness survey alignment on answerbase newQuestionForm ENG-7974
Adjust the background color for answers and questions hover effect ENG-8099
Merge branch 'pop-out-videos-eng-7974'
Fixed flow error ENG-8061
Merge pull request #110 from answerdash/entry-id-not-logged-on-every-evt-eng-8061

# 2017-06-19

Fix Spanish helpfulness label (ENG-8108)
Merge pull request #109 from answerdash/remove-option-to-unsync-qa-eng-7885
Make flow ignore the promise module's index.js.flow file
Trending topics minor improvement: location filter flashing ENG-8102
moving demo scripts to 'ad-demos'
Adjust the font size in suggested question dropdowns ENG-8031
Add a disabled option when there's no related topics

# 2017-06-13

Touch up trending topics styles ENG-8031
added a function to update question's moderated and visible states. (ENG-8093)
Merge branch 'ab-testing-pure-deflection-frontend-integration-1-eng-7992'
Merge pull request #108 from answerdash/trending-topics-select-multiple-topics-eng-8031
Merge branch 'ab-testing-pure-deflection-frontend-integration-eng-7992'

# 2017-06-07

synchronizer: fixing "Cannot redeclare class Query" error
introduce logging to syncmappings.php and syncsettings.php
adding logging for validation errors

# 2017-06-05

Remove siteid check in visitor inclusion logic for MOO's German A/B test (ENG-8036)

# 2017-06-02

Merge branch 'write-custom-code-for-ab-test-inclusion-on-moo-com-german-pages-eng-8036'
archiving unused scripts

# 2017-05-31

Merge branch 'revert-or-update-changes-to-ab-testing-functionality-made-for-the-ring-ab-test-eng-7326'
Merge pull request #106 from answerdash/add-js-api-to-open-answerbase-eng-8027

# 2017-05-31

moving analytics unit test to 'ad-services' repo
moving unit tests for services to 'ad-services' repo (ENG-8063)
moving 'services' to new repo: ad-services (ENG-8063)
Merge pull request #107 from answerdash/adjust-space-for-pure-deflection-ad-eng-7991
decode email's subject and body (for question) (ENG-6798)
turning off the validation for base url in create new site (ENG-8047)
turning off the validation for base url in CT1 Settings (ENG-8047)

# 2017-05-23

Send proper null value to Redshift for page_events.ab_condition (ENG-8049)
fixing SQLiteExecutionContext (ENG-8033)
moving 'queues' to its own repo (ENG-8035)
Merge branch 'fix-ab-testing-exclusion-mechanism-and-make-more-flexible-eng-8033'

# 2017-05-18

this should be done in a branch, reverting back chgs
new EUT routing for /search (ENG-8030)
fixing 'Uncaught TypeError' for Bold Chat for prechat fields (ENG-8024)
Filled a loophole for the live chat switch bug fix eng-7999
Merge pull request #105 from answerdash/live-chat-setting-switch-bug-eng-7999
a few more logging so we know what's going on with 'recordclick' and 'recordentry' end points
adding error logging so i know wwhy it was failing
Don't assume ab_condition is in recordclick arguments (part of ENG-7350)
Merge pull request #104 from answerdash/record-click-new-question-eng-7925
fixing content review UnicodeEncodeError and adding some more logging (ENG-8006)
Merge branch 'populate-page-events-ab-condition-in-postgres-db-eng-7350'
moving answerdash-jquery-2.1.4.js to enduser dir (ENG-8011)
moving utility tasks tests to unit/servies
moving image proxy tests to 'ad-testing'
moving ask new question tests to 'ad-testing' repo
moving ask new question tests to 'ad-testing' repo
moving all db related scripts to 'ad-database' repo
moving 'queries' to ad-database repo
fixing the link to system/logs.php
moving synchronizer to 'ad-testing' repo
moving 'synchronizer' to its own repo (ENG-7997)
Changed trending topics legend from "good shape" to "good health" eng-7961
moving 'database' dir. to its own repo: ad-database, moving test db setup, analytics and activity_etl to ad-testing

# 2017-05-06

for Test db, make sure comments are added to stored procedures
added back missing comments to qazzow stored procedures
Revised the answerdash.min.js load size in snippet.php
remove password reference from dynamic categories config files
archiving unused scripts
Merge pull request #103 from answerdash/remove-lodash-to-improve-load-size-eng-7920
Filter out Ticket Crawls from sites that are temporarily suspended. Adding enabled = 1 lets us filter out individual sites.
set integrations_authentication.enabled to not null
adding enabled column to integrations_authentication
rebase stored procedures from Prod
updating analytics test setup script
updating mysql test setup script per latest db update
rebase dbschema.sql and archive old sql scripts

# 2017-05-02

Tweak CT2 package.json versions to try and resolve breakage
Pin remaining unpinned versions in package.json
Merge pull request #100 from answerdash/remove-snippet-status-flag-on-launchswitch-eng-7909
Remove feature flag for Trending Topics drilldown (ENG-7894)
Merge pull request #102 from answerdash/trending-topics-delete-suggested-question-eng-7960
replace repo-01 with https://repo.answerdash.com/sinopia
Merge pull request #101 from answerdash/trending-topics-actionable-suggested-questions-eng-7951
Test data cleanup
seperate test data from snapshot.sql
cleaning up Test db setup scripts

# 2017-04-26

moving tools-api to a new repo: ad-testing
one more try for, look for KeyError for 'topicgroups' in api response
per ENG-7910, we're nolonger returning 'topicgroups' field for 'recordentry' api
test user updates
End-user tool styles tweak: Make panel buttons uppercase, not all buttons
Another try on the SUBSCRIPTION undefined bug fix eng-7916
we're returning [] for topicgroups for 'recordentry'
Merge branch 'fix-open-answerhub-delay-eng-7910'
adding 'created' to pages table
Fixed a lint error in trendingTopics
Fixed the trending topics redis locale api call bug when there's no data eng-7946
Fixed the flow check error for trending topics eng-7940
Fixed the z-index error for CT1 circle button switch eng-7942
Merge pull request #99 from answerdash/trending-topics-locale-select-load-error-eng-7940
Fixing the SUBSCRIPTION is not defined bug in CT1 settings ENG-7916
Fixed some lint errors on trendingTopics and LaunchSwitch
Merge pull request #98 from answerdash/trending-topics-location-query-fix-eng-7908
Update README.md
Update README.md
fixing 'sslv3 alert handshake failure'
add a potential fix for "Operation timed out after 0 milliseconds with 0 out of 0 bytes received" (ENG-7863)

***************************************************
*** END FURTHER NOTES SUMMARIZING NEEDED        ***
***************************************************

# 2017-04-17

Fix bug with LiveChat integration affecting some customers (ENG-7713)
More switch design enhancements in customer tools (ENG-7775)
Various stylistic enhancements for Trending Topics (ENG-7806, ENG-7874, ENG-7892, ENG-7921, ENG-7874, ENG-7907)

# 2017-04-11

* On LiveChat integration, cover a rare load timing issue affecting AnswerDash chat availability (ENG-7713)
* Upgrade charts and graphs on the Dashboard to use Chart.js version 2 (ENG-7892)
* New launch switch design in customer tools (ENG-7775)

# 2017-03-30

Minor bug fixes and enhancements (ENG-7863, ENG-6200)

# 2017-03-29

Minor bug fixes and enhancements (ENG-7863, ENG-7865)

# 2017-03-25

Backend enhancements updates (ENG-7840)
Japanese and Korean language support improvements (ENG-7851, ENG-7125)

# 2017-03-16

Turn on Trending Topics for all new customers
Fixed the required_error locale issue.
Update Zopim live chat integration instructions (ENG-7814)
Backend enhancements for Salesforce integration (ENG-7833)

# 2017-03-10

* Added core support for Chinese language (ENG-7125)
* Fix live chat availability for certain customers using our LiveChat integration (ENG-7713)
* Testing upgrades and minor bug fixes

# 2017-03-03

Updated Zopim live chat integration instructions
Simplify zopim integration for multiple sites with 1 account (ENG-7814)
Minor bug fixes (ENG-7812, ENG-7627)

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

***************************************************
*** FILL IN GAP IN RELEASE NOTES HERE           ***
***************************************************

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
