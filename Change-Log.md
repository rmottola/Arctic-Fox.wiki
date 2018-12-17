Change Log

* 1.0    - Initial rebranded release.
* 1.1    - More branding updates.
* 1.2    - Fixed google captchas / craigslist reply button not always working properly.
* 1.3    - Partially fixed the default OSX theme missing private window caption buttons. 
          (they now display, but on wrong side, and slightly out of position)
         - Installing *most*  themes will now display private browsing buttons and icon properly on OSX.
         - Updated certificates with those from Firefox ESR60.
* 1.4    - Enabled canvas anti-fingerprinting and private browsing mode by default.
* 1.5    - Reverted version to Pale Moon compatible format for the sake of extensions and themes.
          1.5 is now 27.9.9 (my 5th revision since 27.9.4) Each new release will now be 27.9.xx.
* 27.9.10
        - Fixed the 2 about:home tabs opening at launch.
        - Enabled updater. (WIP)
        - Made a few more branding updates.
        - Replaced default feedback url to macrumors arctic fox forum thread instead of pm's forum.
        - Release notes now goes to my drive with this readme file instead of pm's release notes.
        - Adjusted a few more about:config prefs.
* 27.9.11
        - Finalized rebranding, but left PM's add-ons tab untouched since we 	will be using those
          add-ons with Arctic Fox.
        - Arctic Fox now uses it's own profile and directory. 
	  It no longer uses or shares it with PM. You can now run both at the same time if you wish.
          On Mac the profile is now located in ~/Library/Application Support/Arctic Fox/
          On Linux the profile is in ~/.org.wicknix/arctic fox/
        - appName fixed to report Arctic Fox instead of PM.
        - Added Arctic Fox github page in bookmarks.
        - New icons for Mac and Linux users. My old ones were too hard to see on transparent docks.
        - Fixed glitchy yahoo mail by adding a custom UA for it.
        - Disabled Plug-Ins by default. (Can be enabled or set to click to enable through prefs pane.)
* 27.9.12
        - General web compatibility fixes, updated release notes and link, updated vendor and manual update
          links, and some under the hood changes to allow native building of 32 and 64-bit on 10.6.
* 27.9.12 - extended
- Backport of Mozilla Bug 1500759 - Root parameter dictionaries in AesTask::Init() r=keeler a=abillings     (1cddfcec4)
- Better scoping for code in IDBObjectStore::GetAddInfo. (bcfce71cb)
- backport of Mozilla Bug 1507907 - null check result of CFDateFormatterCreate (a68b23bec)
- backport of Mozilla Bug 1505181 - Use canonical function in TypeNewScript::rollbackPartiallyInitializedObjects (ffc7b3714)
- Backport of Mozilla Bug 1506640 - Trace wrappers rooters during sweep phase (16af4fd05)
- Backport Mozilla Bug 1245024 (b399b918f)
- Backport mozilla Bug 1279303 - Implement change to O.getOwnPropertyDescriptors and update tests (314c7cc76)
- Backport of mozilla Bug 1416774 - Ensure that imgRequestProxy::CancelAndForgetObserver removes itself from the cache validator + Some necessary other dependent backports (a0faf6ec4)
- emable hasInstace among well known symbols (bfd9210d5)
- add InstaceOfOperator (3c391b52c)
- provide ReportValueError for newer code retaining for now js_ReportValueError (279617b0b)
- backport of Mozilla Bug 1054906 - Implement ES6 Symbol.hasInstance (b778ff1d0)
- add testfile for Bug 1278599 - Function[Symbol.hasInstance] should return false when called with a non-callable 'this' (782d21b60)
- Mozilla backport Bug 1252228 - Fix heuristic in PropertyReadNeedsTypeBarrier to avoid bogus type information (2415d5ecf)
- refactor js_ReportValueError to ReportValueError as FF code to better import patches, the actual function itself needs some updating (7029d375b)
- Backport of Mozilla Bug 1492823 - Ensure user input suppression works correctly even after document.open. (e915368c5)
- Backport of Mozilla bug 1496340 - make sure each nsISupports is an nsIX509Cert in nsNSSCertList::Read (45af216f3)
- Backport of Mozilla Bug 1492524 (b0b14f5d4)
- backport of mozilla Bug 1423278 - Correctly instantiate proxy authenticator with a lowercase schema (6acbed687)
- Backport of mozilla Bug 1487098 - Reorder boolean expression to take advantage of short-circuiting (92ac69111)
- Backport of Mozilla Bug 1493347: Drop DataChannelListener on Destroy() (2469aad46)
- first add _setCanonicalName and then apply Mozilla Bug Bug 1236638 - Add JSFunction::setAtom and use it in _SetCanonicalName intrinsic to fire the pre-barrier (3405e66a5)
- Backport of Mozilla Bug 1226762 - Add support for getting original builtin constructors and prototypes in self-hosted code. (a67be4304)
* 27.9.13
- Bug 1139665 - Check content load policy in FetchDriver. r=baku (25ded6c22f64)
- Bug 1143857 - Add FormData serialize support to Fetch API. r=ehsan (1ff28a6f0b77) and enable fetch API in pref.
- best possible (for now)  backport of Mozilla M1487964 (7f48c9cd3)
- upgrade ContentPolicy to InternalContentPolicyType and ExternalContentPolicyType (61759ab90)
- backport of Mozilla M1499028 (c60dccc45)
- backport of mozilla fix M1510471 (3c5b4fb0e)
- new attributes useful for updates (332ff7f30) (partly applied)
- do not use id as ivar, since it is a reserved Obj-C word and confuses the compiler (0ea1f06a8)
- backport SnprintfLiteral from FireFox (f6a739f86)
- upgrade libnestegg to FF 49 version and remove custom allocator (33aa4fca7)
- complete nestegg update as per 84b4b7e346b8 (f389029cf)
- backport attempt for FF mozilla-bug 1269171 (f3dfdfeac)
- backport fix for C++11 (8dbecac3a)


