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
2. `selector`:
    1. for `asyncMode=false` - any jQuery selector, HTMLelement(s) or jQuery elements;
    2. for `asyncMode=true` - selector which must satisfy MutationSummary [requirements](https://github.com/rafaelw/mutation-summary/blob/master/APIReference.md#supported-selector-syntax), to overcome it use `predicate` option.
3. `options` (object), optional:
    1. `predicate` (jQuery selector | function (HTMLElement el){}), default value: `null` - after-check to ensure that found element can be translated, it's used when `asyncMode=true`;
    2. `requiredAttributes` (string), default value: `null` - if required attributes dynamically changes use it to track their values;
    3. `toProfileUrl` (functon (HTMLElement el){}), default value: `(el) => $(el).closest("a").prop("href")` - for "artist" mode only, a function that gets the link to artist profile from the element;
    4. `toTagName` (functon (HTMLElement el){}), default value: `(el) => el.innerText` - for "tag" and "artistByTag" only, a function that gets tag name from the element;
    5. `tagPosition` (string), defautl value: `"afterend"` - where insert tag translation relative to the element, possible values are `"beforebegin"`, `"afterbegin"`, `"beforeend"`, and `"afterend"`;
    6. `classes` (string), default value: `""` - classes which must be added to translation container;
    7. `asyncMode` (boolean), default value: `false` - if it's `false` then will be translated only elements present in DOM at the moment of the call, if it's `true` then dynamically added element will be translated too;
    8. `onadded` (function (jQuery el){}), default value: `null` - a function that will be executed after adding translation and takes the translation.