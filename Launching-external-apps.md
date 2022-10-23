# Anyone can edit freely.
If you have a good examples, please share it.

## To use this function
* [SPCNMH](https://github.com/YoshifumiFuyuno/SPC-Native-Messaging-Host) must be installed.
* Require nativeMessaging permission. (<a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "General" -> "Bookmarklet: request optional_permissions")

After meeting the above conditions, restart your browser.

## Usage
Use this as a bookmarklet.

<ul>
	<li><a id="spcspcsendnativemessage"></a><code>spc.spc.sendNativeMessage(message)</code>
		<ul>
			<li>Parameters
				<dl>
					<dt><var>message</var></dt>
					<dd><code>object</code>. An object with the following properties:
						<dl>
							<dt><var>path</var> (Optional)</dt>
							<dd><code>string</code>. External program path and arguments.</dd>
							<dt><var>cwd</var> (Optional)</dt>
							<dd><code>string</code>. Current working directory.</dd>
						</dl>
					</dd>
				</dl>
			</li>
			<li>Return value<br>
				<a target="_blank" href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise">Promise</a>.
			</li>
		</ul>
	</li>
</ul>

### e.g.
```javascript
javascript:spc.spc.sendNativeMessage({path: String.raw`"C:\Program Files\Google\Chrome\Application\chrome.exe" "${{searchTerms}}"`});
```
```javascript
javascript:spc.spc.sendNativeMessage({path: String.raw`"C:\Program Files\Google\Chrome\Application\chrome.exe" "${location}"`});
```
```javascript
javascript:spc.spc.sendNativeMessage({path: String.raw`start yt-dlp -P "%USERPROFILE%\Desktop" "${location}"`});
```
```javascript
javascript:{const filepath = `%temp%\\${location.pathname.split("/").pop()}`; spc.spc.sendNativeMessage({path: String.raw`curl -o "${filepath}" "${location}" & mspaint.exe "${filepath}"`})};
```

Note:
Currently, the exe version of SPCNMH runs as an x86 application. Therefore, on Windows x64, the environment variable "%ProgramFiles%" refers to "C:\Program Files (x86)".