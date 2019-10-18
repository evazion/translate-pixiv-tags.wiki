### ESLint

Use [ESLint](https://eslint.org/) and/or ESLint plugin for your IDE to check code style.

You need to install the following packages via the npm:

`npm install eslint eslint-plugin-import eslint-config-airbnb-base eslint-plugin-unicorn eslint-plugin-sonarjs`

You can install the packages either locally to the project directory with param `--save-dev` or globally with param `--global` and then setup your IDE like [here](https://www.npmjs.com/package/eslint-config-airbnb-standard#setup-your-ide--editor).

### Disabling of rules

In case when you think a rule cannot or shouldn't be satisfied, use temporal disabling of rules:
```javascript
// eslint-disable-next-line no-alert, quotes
alert('sample text');

alert('another text'); // eslint-disable-line no-alert, quotes

/* eslint-disable no-alert, quotes */
alert('here');
alert('you');
alert('must');
alert('use');
alert('block');
alert('comments');
/* eslint-enable no-alert, quotes */
```