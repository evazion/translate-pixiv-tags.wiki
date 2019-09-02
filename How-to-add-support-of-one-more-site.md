# Requirements
Before starting to implement the support, you must satisfy two requirements:
1. You must know JavaScript, HTML, and CSS;
2. All links in artist URLs to the site must have the same schema because an artist will be found only at complete link match.

# Implementation
1. Fork this repository;
2. To the header of `translate-pixiv-tags.user.js` add [`@match`](https://www.tampermonkey.net/documentation.php#_match) line to allow script run on the site;
3. In `translate-pixiv-tags.user.js` implement the function `initializeTheSiteName`:
    1. You may call [`GM_addStyle`](#gm_addstyle) to add some CSS;
    2. Call the [`findAndTranslate`](#findandtranslate) to determine what and how to translate;
    3. Add comments to the calls: what it translates and page example.
4. In `translate-pixiv-tags.user.js` add to the function `initialize` a case for calling the `initializeTheSiteName`;
5. Push the changes and make a pull request.

Make sure that your code translates only what it must.

If some element cause popups on hover, do not add translated tags into it.

You can check out other initializing function as examples.

# GM_addStyle
Tampermonkey's function that adds to page passed CSS styles.

# findAndTranslate
Function for translating elements, it takes three arguments:
1. `mode` (string):
    1. `"tag"` - translate element as a regular tag;
    2. `"artist"` - translate element as an artist tag by the link to his profile;
    3. `"artistByName"` - translate element as an artist by his Danbooru tag name.
2. `selector` (string, HTMLElement, jQuery):
    1. for `asyncMode=false` - any jQuery selector, HTMLelement(s) or jQuery elements;
    2. for `asyncMode=true` - selector which must satisfy MutationSummary [requirements](https://github.com/rafaelw/mutation-summary/blob/master/APIReference.md#supported-selector-syntax), to overcome it use `predicate` option.
3. `options` (object), optional:

| Property | Type | Default value | Description |
|---|---|---|---|
| predicate | jQuery selector, function (HTMLElement&nbsp;el) | `null` | after-check to ensure that found element can be translated, it's used when `asyncMode=true`|
| requiredAttributes | string | `null` | if required attributes dynamically changes, use it to track their values |
| toProfileUrl | functon (HTMLElement&nbsp;el) | `(el) => $(el) .closest("a") .prop("href")` | for "artist" mode only, a function that gets the link to artist profile from the element |
| toTagName | functon (HTMLElement&nbsp;el) | `(el) => el.innerText` | for "tag" and "artistByTag" only, a function that gets tag name from the element |
| tagPosition | string | `"afterend"` | where insert translation relative to the element, possible values are `"beforebegin"`, `"afterbegin"`, `"beforeend"`, and `"afterend"`. They have the same meaning as for [`insertAdjacentHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentHTML#Parameters) |
| classes | string | `""` | classes which will be added to translation container, there is only one built-in class: `inline`, but you can you other classes defined by the site |
| asyncMode | boolean | `false` | if it's `false` then will be translated only elements present in DOM at the moment of the call, if it's `true` then dynamically added elements will be translated also |
| onadded | function (jQuery&nbsp;el) | `null` | a function that will be executed after adding translation in DOM and takes the translation container |
