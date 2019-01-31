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
* 27.9.14
-    Backport of Mozilla Bug 1267338. Remove dead codepath for the case when we opened a window even though popupState was openAbused, since we never open a window in that situation (4930e3b)
-    slightly modernize code, use nsPIDOMWindow and prepare for next patch (37e709e) (with missed win32 code plugged in)
-    Backport of Mozilla Bug 1222516 part 1. Add a window API for opening a window with navigation and a given docshell loadinfo to use for the navigation. (d4c222d)
-    Backport of Mozilla Bug 1222516 part 2. Add a window API for opening a window passing through a boolean indicating that no opener should be set on the result. (c325946)
-    first batch to transition nsIDOMWindow to nsPIDOMWindow at about TenFourFox level (dba0706)
-    update also GetOpener to nsPIDOMWindow (701c46e)
-    Backport of Mozilla Bug 1207245 - part 1 - move RefCounted to its own file (1acef0a)
-    Bug 1207245 - part 2 followup - add more mozilla/RefCounted.h (31cad50)
-    Bug 1207245 - part 0 - fix why-did-we-allow-that tests in TestRefPtr.cpp (cad11cb) (80ef6dfdb)
-    backport of Bug 1188696 - Remove the XPCOM dependencies in nsRefPtr.h (6c28607)
-    backport of Bug 1188696 - Hoist nsRefPtr.h into MFBT (e892acb)
-    Backport of Bug 1138967 - Part 3: Add D3D11 YCbCr texture clients and upload on the client side (2e42181)
-    Bug 1038536 - Flatten image/src/ directory (3adb2d6)
-    Bug 1038536 - Flatten image/public/ directory (22329f3)
-    Bug 1038536 - Flatten image/decoders/icon/qt/public/ directory. (7b5b8b2)
-    Bug 1038536 - Update header guard after flatten image/build (20e1614)
-    Bug 1116905 - part 2 - add MakeAndAddRef helper function to facilitate constructing TemporaryRef (9c85f45)
-    Bug 1139781 - Implement VideoPlaybackQuality for MediaCodecReader. (1a7c6c0)
-    Bug 1138825 - Fix the crash at mAudioPromise: call decode audio data when the audio queue is empty and check the mAudioPromise is empty or not. (3f5d3a1)
-    Bug 875247 - Add support for DXVA2 via D3D11 (2ca4912)
-    Bug 1145513 - Upload YCbCr image data on the client side when using d3d9 layers. (50f7a69)
-    Bug 1053563 - Use a static create function to replace InitWith for TextureClient. (dd1c8fc)
-    Bug 1145764 - Add some default-disabled logging to TextureClientPool (1cfc0d1)
-    Bug 1120780 - Fallback on lock_ycbcr when ColorConvertor fails (3a9b893)
-    Bug 1161815: Use a single ID2D1SolidColorBrush per DrawTarget. (a70b72e)
-    Bug 1160485 - remove implicit conversion from RefPtr to TemporaryR…ef; (e6e6224)
-    Bug 1116905 - part 3 - remove dependence on implicit conversion from T* to TemporaryRef, gfx changes; (f71d3ff)
-    Bug 1116905 - part 1 - remove dependence on implicit conversion from T* to TemporaryRef, non-gfx changes; (f667149)
-    implement Event.srcElement as alias (6c1ee1c)
-    1116905 - part 4 - remove implicit conversion from non-nullptr T* to TemporaryRef (f94c680)
-    Bug 1031152 - Define a JS public API for working with SavedFrame instances (2aa4172)
-    Update TLD's from ESR 60 (b9dbe0c)
-    Bug 1135535 part 1 - Suppress C4805 unsafe mix type warnings in js/src and mark that warning an error on MSVC. (dc65562)
-    Bug 1135535 part 2 - Fix C4067 unexpected token in js/src and mark this warning an error on MSVC. (5ee1a47)
-    Bug 1135535 part 3 - Fix C4258 definition ignored warnings and mark it an error in js/src on MSVC. (0d6bdd2)
-    Bug 1136925 part 1. Stop passing a parent to JS_CloneObject (02806f3)
-    Bug 1136925 part 2. Stop passing a parent to Wrapper::New. (1d51cbd)
-    Bug 1131803. Remove the use of parents from SandboxCallableProxyHandler and SandboxProxyHandler. (43015c1)
* 27.9.15
-    Bug 1101903 - Part 1: Convert SharedContext::strict to a method. (c419cb895)
-    Bug 1101903 - Part 2: Allow parsing and emitting strict mode code in smaller than script-sized units. (d00819026)
-    Bug 1124362 - Allow strict-reserved names to be method names. (6fd24146f)
-    Bug 1066227 - Part 1: Create a clean way to create lexical bindings at initalizer sites. (2305b65c6)
-    Bug 1066227 - Part 2: Rename objectLiteral() propertyList() in preparation for classes. (e53b9cf12)
-    Bug 1066227 - Part 3: Parser support for basic ES6 ClassStatements (Nightly Only). (5ff4cb3b9)
-    Bug 1066227 - Part 4: Reflect.parse support for ClassStatements (a67bae8a3)
-    Bug 1066227 - Tests. (ebe27243e)
-    Bug 1066229 - Part 1: Create a clean way to emit lexical initializers (2d4900e5b)
-    Bug 1066229 - Part 2: Factor EmitPropertyList() out of EmitObject(). (09b97b557)
-    Bug 1066229 - Part 3: Create JSOP_INITLOCKEDDPROP, which adds non-configurable non-writable non-enumerable properties. (80d4961b4)
-    Bug 1066229 - Part 4: Create JSOP_INITHIDDENPROP, which adds non-enumerable properties. (1c79190e4)
-    Bug 1066229 - Follow up: Enable |let| in ecma_6/Class/ in browser JS reftests. (12a117456)
-    Bug 1066229 - Tests. (8577d220a)
-    Bug 1066229 - Tests. (957f4fead) (99ddd8387)
-    Bug 1134638: 10. Inline SIMD comparisons in Ion (6bafd7b98)
-    Bug 1134638: 11. Add type checks in move emitter and LIR generation (a7ae1e2b2)
-    Bug 1134638: 12. Inline with{X,Y,Z,W} in Ion (abd1dd915)
-    Bug 1134638: 13. Inline splat in Ion (ca6db67bb)
-    Bug 1134638: 14. Inline SIMD getters (signMask, .x, .y, .z, .w) in Ion (ea8a76e4f)
-    Bug 1134638: 15. Inline select/bitselect in Ion (7ebcd4d06)
-    Bug 1134638: 16. Use more macros (2f5090a52) (21b0da255) 




