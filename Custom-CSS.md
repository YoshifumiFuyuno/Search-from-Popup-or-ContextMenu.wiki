# Anyone can edit freely.
If you have a good CSS, please share it.

## Press to expand/collapse

***

### For "Highlight" (<a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "Highlight")

<details><summary>/*# Display the corresponding shortcut key */</summary>

```CSS
[data-spcmark]::after {
  content: attr(data-spcmark);
  vertical-align: super;
  font-size: 80%;
}
```
</details>

<details><summary>/*# Highlight is underlined */</summary>

```CSS
[data-spcmark] {
  background: transparent;
  border-bottom: .2em solid tan;
}
[data-spcmark="0"] {
  border-bottom-color: aqua;
}
[data-spcmark="1"] {
  border-bottom-color: hotpink;
}
[data-spcmark="2"] {
  border-bottom-color: plum;
}

/* Omit 3 to 8 */

[data-spcmark="9"] {
  border-bottom-color: red;
}
```
</details>

***

### For "Popup/icons look" (<a href="#SPC!Options"><img src="https://raw.githubusercontent.com/YoshifumiFuyuno/Search-from-Popup-or-ContextMenu/57db9db/src/res/icons/icon48.png" width="16">add-on options</a> -> "Popup/icons look")

<details><summary>/*# Do not animate moves when "Popup animation duration" is enabled */</summary>

```CSS
.spc-content{transition-property:opacity;}
```
</details>

<details><summary>/*# Size, position and contrast of icons displayed above folder icons */</summary>

```CSS
.icon > .iconInFolder {
  width: 60%; /*0 is hidden*/
  height: 60%;
  right: 0;
  left: auto;
  bottom: auto;
  filter: contrast(1.5);
}
```
</details>

<details><summary>/*# order */</summary>

```CSS
.spc-engines,.spc-eFolder{flex-flow:wrap-reverse;}
```
</details>

<details><summary>/*# Show Subfolder Below */</summary>

```CSS
.spc-eFolder{bottom:auto; top:85%;}
```
</details>

<details><summary>/*# Subfolder Position and Icon Order */</summary>

```CSS
.spc-eFolder {
  flex-flow: wrap-reverse;
  left: 0;
  transform: none;
}
```
</details>

<details><summary>/*# Subfolder display speed: 0s when "Popup animation duration" is enabled */</summary>

```CSS
.spc-eFolder{transition-duration:0s;}
```
</details>

<details><summary>/*# Width and number of columns in engine name display mode */</summary>

```CSS
.s-nameOnly,
.s-iconAndName {
  --name-width: 50px;
  --col: 5;
}
```
</details>

<details><summary>/*# hover animation (recommend: "Icon hover behaviour" -> "Nothing (no hover effect)") */</summary>

```CSS
@{hoverSet_hover} {
  transition: transform .5s;
  transform: rotateY(360deg);
}
```
</details>

<details><summary>/*# Background color: gradient */</summary>

```CSS
.spc-content,.spc-eFolder{background:linear-gradient(#ace0f9,#fff1eb);}
```
</details>

<details><summary>/*# Background color: Translucent gradient */</summary>

```CSS
.spc-content,.spc-eFolder{background:linear-gradient(45deg,rgba(150,251,196,0.8) 0%,rgba(249,245,134,0.8) 100%);}
```
</details>

<details><summary>/*# Background color: Animation */</summary>

```CSS
.spc-content,
.spc-eFolder {
  background: linear-gradient(45deg, #f4ffcd, #f5c1ff);
  background-size: 400% 400%;
  animation: 6s infinite sample;
}
@keyframes sample {
  0%{background-position: 100% 0%}
  50%{background-position: 0% 100%}
  100%{background-position: 100% 0%}
}
```
</details>

<details><summary>/*# Tooltip display speed: 0s */</summary>

```CSS
@{tooltip_hover}{transition-delay:0s;}
```
</details>

<details><summary>/*# Add badge to icons that have "(en)" in the engine name */</summary>

```CSS
li[data-name*="(en)"] > * > .icon::before {
  .spc-badge;
  content: "E";
  /* Can be customized (individual) */
}
```
<details open><summary>&nbsp;&nbsp;&nbsp;&nbsp;/*## Can be customized (collective) */</summary>

```CSS
.spc-badge {
  right: auto;
  top: auto;
  left: 50%;
  transform: translateX(-50%);
  background: initial;
  text-shadow: 1px 1px 0 #FFF, -1px 1px 0 #FFF, 1px -1px 0 #FFF, -1px -1px 0 #FFF;
  bottom: -5px;
  color: green;
}
```
</details>
<details open><summary>&nbsp;&nbsp;&nbsp;&nbsp;/*## Can be customized (collective) other */</summary>

```CSS
.spc-badge {
  background: white;
  color: red;
  border: 1px solid blue;
  opacity: .8;
  right: initial;
}
```
</details>
</details>

<details><summary>/*# When "Show last used engine first" is enabled, change the order of subfolders only */</summary>

```CSS
.spc-engines > li{order:0 !important;}
```
</details>