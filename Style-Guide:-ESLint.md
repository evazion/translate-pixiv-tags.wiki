### ESLint

Use [ESLint](https://eslint.org/) and/or ESLint plugin for your IDE to check code style.

The repo already has `package.json` so you just need to locally install listed packages:
run `npm install` in the project folder.

### Disabling of rules

It's OK to mute warnings and errors if you think that the code is OK and there is no other good way. In such case use one of three ways to temporally disable rules:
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