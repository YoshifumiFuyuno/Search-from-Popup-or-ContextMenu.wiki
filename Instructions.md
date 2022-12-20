# table of contents
1. [About](#about)
   1. [detail](#detail)
1. [Add search engine](#add-search-engine)
1. [Change keyboard shortcuts](#change-keyboard-shortcuts)
1. [Tips](#tips)
1. [How to use Omnibox search](#how-to-use-omnibox-search)
   1. [How to specify the engine by name or URL](#how-to-specify-the-engine-by-name-or-url)
   1. [How to specify with Hotkey](#how-to-specify-with-hotkey)
      1. [input example](#input-example)
1. [Quick setup](#quick-setup)
1. [Problems?](#problems)
1. [I don't know how to add a particular site...](#i-dont-know-how-to-add-a-particular-site)
1. [Advanced usage](#advanced-usage)
1. [Bookmarklet APIs (experimental)](#bookmarklet-apis-experimental)
1. [Launch external applications (other browsers, yt-dlp, etc.)](#launch-external-applications-other-browsers-yt-dlp-etc)
1. [How to install on Chromium-based browsers such as Google Chrome](#how-to-install-on-chromium-based-browsers-such-as-google-chrome)

## About
This WebExtension is a fork of "Swift Selection Search (SSS)".  
This is a customized version of SSS for *my own use*.

When you select text or image on a webpage, you can quickly search from the popup or contextmenu.

**By default, popup appears when you drag an image, selected text, or link, but you can choose from the following behaviors.**  
	&nbsp;&nbsp;<a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "Popup/icons behaviour" -> "Opening behaviour":  
	&nbsp;&nbsp;(Off / Auto / Hold Alt / Keyboard-only / Middle mouse button / Click / Drag)

There are <a target="_blank" href="https://addons.mozilla.org/firefox/addon/searchfrompopuporcontextmenu/">Firefox</a> and <a target="_blank" href="https://microsoftedge.microsoft.com/addons/detail/hlikagndoiibjkblhopoajeonpkfgiko">Microsoft Edge</a> versions.  
Microsoft Edge version also works with <a href="#how-to-install-on-chromium-based-browsers-such-as-google-chrome">Chromium-based browsers such as Google Chrome</a>, but there's no technical support.

### detail
please see <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/blob/master/README.md#readme">this page</a>

## Add search engine
* Add the engine you need in one click.  
  <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/wiki/Example-engines">Example engines</a> page

* Other method  
  <img src="https://addons.cdn.mozilla.net/user-media/previews/full/226/226002.png" alt="add search engine from the text box context menu" title="add search engine from the text box context menu" width="250">

* Add manually  
  <a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "Search engines" -> "Add engine" button

* Import Firefox browser One-Click Search Engines  
  <a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "Search engines" -> "Load Firefox search engines"<br>
  Firefox 79 or later: User-added engines can be imported. However, due to changes in the Firefox specification, the default built-in engine cannot be imported. Instead, add it from <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/wiki/Example-engines">Example engines</a> page etc.

## Change keyboard shortcuts
* Firefox: [Manage extension shortcuts in Firefox](https://support.mozilla.org/kb/manage-extension-shortcuts-firefox).
* Chrome, Edge: Type `chrome://extensions/shortcuts` in the address bar and press Enter.

## Tips
If you select a search engine while popup searchBox is empty, it will be searched by the contents of the clipboard.

## How to use Omnibox search
### How to specify the engine by name or URL:
`s [!Engine name OR URL] searchQuery`  
e.g. `s !google searchQuery`  
Partial match. Not case-sensitive. After the space, it is interpreted as searchQuery.

### How to specify with Hotkey:
1. Set Hotkey to the search engine from <a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a>. (For example `g`)
1. Type `s !g searchQuery` in your browser Omnibox(address bar) and confirm, and the engine associated with `g` will search.

If you omit `!g`, you will be searched with the engine associated with `Enter`. It may be useful to set Enter to the Hotkey of the engine you use most often.

#### input example:
| Hotkey | Omnibox Input |
| ---- | ---- |
| Enter | `s searchQuery`<br> or <br>`s !enter searchQuery` or <br>`s "!searchQuery"` |
| g | `s !g searchQuery` |
| Ctrl+g | `s !c+g searchQuery` |
| Shift+g | `s !s+g searchQuery` |
| Alt+g | `s !a+g searchQuery` |
| Meta+g | `s !m+g searchQuery` |
| Ctrl+Shift+g | `s !cs+g searchQuery` |
| Ctrl+Shift+Alt+g | `s !csa+g searchQuery` |
<br>

Suggestions can also be used if the suggestion function is enabled.  
The tab that displays the results follows the [instructions from the browser](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API/omnibox/OnInputEnteredDisposition).  
For example, if you want to do multipleSearch, you can use <kbd>Alt+Enter</kbd> to open a new tab.  
cf. [Firefox keyboard shortcuts](https://support.mozilla.org/en-US/kb/keyboard-shortcuts-perform-firefox-tasks-quickly#w_windows-tabs), [Chrome keyboard shortcuts](https://support.google.com/chrome/answer/157179)

If two or more extensions define the same keyword(`s`), then the extension that was installed last gets to control the keyword. Any previously installed extensions that defined the same keyword will no longer be able to use the omnibox API.

## Quick setup
<ol>
	<li>Add new search engines using the <em>Add engine</em> button in the <em>Search engines</em> section below. SSS comes with a few examples! You can also load engines from Firefox (the ones used in the search bar).</li>
	<li>Engines appear in a popup and/or context menu when you select text on a page. When you click one, the search URL you defined is called and <code>{searchTerms}</code> gets replaced by whatever text is selected.</li>
	<li>For customizing popup look, context menu, click behaviour, etc, please explore the <a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> page. ;)</li>
</ol>

## Problems?
<blockquote>
	<ul>
		<li>Some blocking lists in your ad blocker can stop certain search engine icons or names from loading! If an icon doesn't show up, please check that. (ex.: YouTube may be blocked by <i>Fanboy's Annoyance List</i>. Sometimes simply renaming "YouTube" to something else like "YouTub" works too!)</li>
		<li>Some search engine icons may not appear if they are <code>resource://</code> links (some imported engines have those). This is normal, unfortunately. Please try finding another icon for the engine, or delete the icon link and SSS will try getting it for you.</li>
		<li>If the popup does not appear at all on a website or parts of a website, it may be due to that site's content policy. For example, <i>addons.mozilla.org</i> disables page modifications, and <i>bugzilla.mozilla.org</i> can block images. If, however, you think this may be an incompatibility with SSS, please report it using the <a target="_blank" href="https://github.com/CanisLupus/swift-selection-search/issues">SSS issues page</a> and I'll see what I can do!</li>
		<li>Is your problem not here? Or maybe you found a bug? Contact me or post an issue <a target="_blank" href="https://github.com/CanisLupus/swift-selection-search/issues">SSS issues page</a>.</li>
	</ul>
</blockquote>
<ul>
	<li><em>Fork(This Extension)-specific issues please contact <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/issues">GitHub Issues</a> in Japanese or Your first language.</em></li>
	<li>Why doesn't it work in Reader View?
		<ul>
			<li>Browser limitations.</li>
		</ul>
	</li>
	<li>Why doesn't it work in PDF viewer?
		<ul>
			<li>Browser limitations.</li>
		</ul>
	</li>
	<li>Why doesn't bookmarklet work in the sidebar?
		<ul>
			<li>Browser limitations.</li>
		</ul>
	</li>
	<li>Firefox only
		<ul>
			<li>For the extension to work on the Mozilla Web site, you must change the "<var>privacy.resistFingerprinting.block_mozAddonManager</var>" and "<var>extensions.webextensions.restrictedDomains</var>". Please refer to <a target="_blank" href="https://www.ghacks.net/2017/10/27/how-to-enable-firefox-webextensions-on-mozilla-websites/">How to enable Firefox WebExtensions on Mozilla websites - gHacks Tech News</a></li>
			<li>For the popup to work with https://raw.githubusercontent.com/mozilla/web-ext/master/README.md , etc., you must disable the <a target="_blank" href="https://en.wikipedia.org/wiki/Content_Security_Policy">Content Security Policy(CSP)</a>. Please refer to <a target="_blank" href="https://www.ibm.com/support/pages/disabling-content-security-policy-csp">Disabling Content Security Policy (CSP) - IBM</a>. <strong>Not recommended</strong>.</li>
		</ul>
	</li>
</ul>

## I don't know how to add a particular site...
<details>
	<summary>[Press to expand/collapse]</summary>
	<ul>
		<li>After using a search bar on a website, the site will usually place what you searched for in the URL somewhere. For example, if you search for <em>Firefox Add-ons</em> on Google, Google adds <code>q=Firefox+Add-ons</code> to the URL (among probably a lot of other things). <var>q</var> is the parameter Google uses for user queries. Other sites will use different structures, but what you wrote should be there (unless the site uses POST requests, but that's another story!).</li>
		<li>SSS needs a search URL that says <code>{searchTerms}</code> in the part where your query usually goes. In the previous example, that means replacing <code>q=Firefox+Add-ons</code> with <code>q={searchTerms}</code>.</li>
		<li>Tips
			<ul>
				<li>Check the search URLs of the search engines that come with SSS! They may help.</li>
				<li>Many websites use the <em>?</em> symbol and then add a lot of parameters separated with the <em>&</em> symbol. You'll usually be looking for the parameter that represents your query and replacing that with <code>{searchTerms}</code>.</li>
				<li>Most of the time, the URL also contains a lot of unnecessary parameters. Removing them is mostly trial and error.</li>
				<li>Sometimes it's not a parameter, and sometimes it's in another place in the URL. Sometimes websites are complicated. :(</li>
			</ul>
		</li>
	</ul>
</details>

## Advanced usage
<details>
	<summary>[Press to expand/collapse]</summary>
	<ul>
		<li>
			Being able to change the encoding is sometimes essential for websites that use non-latin alphabets like Japanese, Chinese, etc. If you run into problems with such websites try changing the encoding from UTF-8 to a more adequate one (it depends on what encoding the website uses for its search!).
		</li>
		<li>
			Most <a target="_blank" href="https://developer.mozilla.org/docs/Web/API/URL#Properties">JavaScript URL properties</a> are available for search URLs as <code>{hash}</code>, <code>{host}</code>, <code>{hostname}</code>, <code>{href}</code>, <code>{origin}</code>, <code>{password}</code>, <code>{pathname}</code>, <code>{port}</code>, <code>{protocol}</code>, <code>{search}</code> and <code>{username}</code>. For example, if <code>{hostname}</code> is present in the search URL when searching, it will be replaced by the website domain you are on (ex.: google.com).
		</li>
		<li>
			<code>{searchTerms}</code> supports text replacements in the format <code>{searchTerms{original text|new text}}</code>, allowing multiple pairs of <code>{original text|new text}</code>.
			<ul>
				<li>
					So if you want to always replace spaces in your search with "+", and "@" with "at", you can use <code>{searchTerms{ |+}{@|at}}</code> in your search engine.
				</li>
				<li>
					Since SSS uses the special characters <code>\</code>, <code>{</code>, <code>|</code>, and <code>}</code> for delimiting the replacements, if you want to use these characters in the replacement itself, you should precede them with a <code>\</code>. This is called "escaping characters". For example, <code>{searchTerms{\{|\}}}</code> replaces <i>{</i> with <i>}</i> in your text and <code>{searchTerms{ |\\}}</code> replaces spaces with a <i>\</i>.
				</li>
				<li>
				Replacements can also be <a target="_blank" href="https://developer.mozilla.org/docs/Web/JavaScript/Guide/Regular_Expressions">regular expressions</a>. If you don't know these, it's okay. It's way beyond the scope of these instructions to explain them.
				<ul>
					<li>
						These come in the form of either <code>{searchTerms{re/your_regex_here/flags_here}}</code>, where the selected text will be replaced with only the characters that match the expression, or <code>{searchTerms{re/your_regex_here/flags_here|replacement}}</code>, where the match will be replaced with the replacement. If you use the <code>g</code> flag that matches all occurrences, each of them will be replaced with the replacement.
					</li>
					<li>
						Replacements support match groups, so $1 in the replacement corresponds to the first match, $2 to the second, etc.
					</li>
					<li>
						As examples, if you want to remove all non-alphanumeric characters from the searchTerms you can use <code>{searchTerms{re/[0-9a-z]/gi}}</code> (<code>g</code> finds all matches and <code>i</code> is case insensitiveness). To find words separated by spaces and switch them you can use <code>{searchTerms{re/(\w+)\s+(\w+)/g|$2 $1}}</code>. This will transform any two words like "John Smith" into "Smith John".
					</li>
				</ul>
			</ul>
		</li>
		<li>
			<code>{searchTerms}</code> supports using only part of the selected text with the indexing format <code>{searchTerms[index]}</code> or <code>{searchTerms[start:end]}</code> (start and end both optional).
			<ul>
				<li>
					<code>{searchTerms[index]}</code> allows selecting a character at a certain position (zero based), so if you search for "Firefox" and use <code>{searchTerms[0]}</code> you will get "F", and if you use <code>{searchTerms[2]}</code> you will get "r".
				</li>
				<li>
					<code>{searchTerms[start:end]}</code> is for multiple characters, so <code>{searchTerms[0:2]}</code> for "Firefox" gives you "Fi", <code>{searchTerms[2:5]}</code> gives you "ref", <code>{searchTerms[2:]}</code> gives you "refox", and <code>{searchTerms[:5]}</code> gives you "Firef".
				</li>
				<li>
					Indexing with negative numbers is also allowed, where <code>{searchTerms[-1]}</code> gives the last character of the selected text, and <code>{searchTerms[-3:]}</code> gives the last three.
				</li>
			</ul>
		</li>
		<li>
			<code>{searchTerms}</code> support functions. These are in the format <code>{searchTerms(function_name)}</code>.
			<ul>
				<li>
					<code>{searchTerms(lowercase)}</code> and <code>{searchTerms(uppercase)}</code> respectively convert the text to <i>lower case</i> and <i>UPPER CASE</i>.
				</li>
				<li>
					<code>{searchTerms(encodeURIComponent)}</code> applies URL encoding to the text, replacing forbidden URL characters with their escaped versions. For example, % is replaced by %25, / is replaced by %2F, etc. NOTE: SSS <strong>always</strong> applies URL encoding after all replacements happen (otherwise the URL could have invalid characters), so this function should be used only for the rare sites that apply encoding more than once, or apply encoding and then do additional modifications.
				</li>
			</ul>
		</li>
		<li>
			Any <code>{searchTerms}</code> modifications (replacements, indexing, functions) can be used in conjunction. So something like <code>{searchTerms[2:5]{ |+}{@|at}(lowercase)}</code> is valid and will apply each modification in the given order, so first selecting only characters 2, 3 and 4, then converting any spaces and @, and then converting the result to lowercase.
		</li>
	</ul>
</details>

## Bookmarklet APIs (experimental)
<p>please see <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/wiki/Bookmarklet-APIs">this Wiki</a></p>

## Launch external applications (other browsers, yt-dlp, etc.)
<p>please see <a target="_blank" href="https://github.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/wiki/Launching-external-apps">this Wiki</a></p>

## How to install on Chromium-based browsers such as Google Chrome
1. Download [spc.crx (right-click and select "Save link as...")](https://edge.microsoft.com/extensionwebstorebase/v1/crx?response=redirect&x=id%3Dhlikagndoiibjkblhopoajeonpkfgiko%26installsource%3Dondemand%26uc) from Microsoft Edge Addons.  
   If you cannot download it, please use another browser or curl.  
   e.g.
   ```
   curl -o spc.crx -L "https://edge.microsoft.com/extensionwebstorebase/v1/crx?response=redirect&x=id%3Dhlikagndoiibjkblhopoajeonpkfgiko%26installsource%3Dondemand%26uc"
   ```
1. Unpack crx with 7-Zip or similar.
1. Type `chrome://extensions` in the address bar and press Enter.
1. Enable Developer Mode by clicking the toggle switch next to Developer mode.
1. Click the Load unpacked button and select the extension directory(2.).
1. (Optional) Disable Developer Mode.

To update, overwrite the extension directory.  
**Please note that this is not an automatic update.**

![Loading an unpacked extension](https://wd.imgix.net/image/BhuKGJaIeLNPW9ehns59NfwqKxF2/vOu7iPbaapkALed96rzN.png)