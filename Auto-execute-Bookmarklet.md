# Anyone can edit freely.
If you have a good Bookmarklet, please share it.

## Press to expand/collapse

<details open><summary><a id="blocklist"></a>/*# Blocklist */</summary>

```javascript
switch(location.hostname) {
  case 'www.google.com':
    return true;
}
```
</details>

<details open><summary><a id="automaticsearch"></a>/*# Automatic search (when the Ctrl key is not pressed) */</summary>

```javascript
if(!spc.spc.event.modifiers?.includes("Ctrl")) // ?. is supported in Firefox 74 / Chrome 80 or later
  return spc.spc.runSearch({engine:"Google", query:{searchTerms}}), true;
```
</details>

<details open><summary><a id="filtersearchenginesbasedontheselectedword"></a>/*# Filter search engines based on the selected word (For <a target="_blank" href="https://en.wikipedia.org/wiki/International_Standard_Book_Number">ISBN</a>) */</summary>

```javascript
if(/^\d{13}$/.test(getSelection().toString().replaceAll("-", "").trim())) {
  setTimeout(()=>{
    const fbox = spc.spc.popup.querySelector("#commandbox");
    fbox.value = "book";
    fbox.dispatchEvent(new InputEvent("input"));
  }, 300);
}
```
</details>

<details open><summary><a id="calc"></a>/*# Calc */</summary>

```javascript
return 1 + 1 + '';
```
</details>

<details open><summary><a id="addstring"></a>/*# Add string */</summary>

```javascript
return getSelection() + '@add';
```
</details>

<details open><summary><a id="auto-hidepopuponmouseleave"></a>/*# Auto-hide popup on mouseleave */</summary>

```javascript
spc.spc.popup.addEventListener("mouseleave", spc.spc.popup.hide);
```
</details>