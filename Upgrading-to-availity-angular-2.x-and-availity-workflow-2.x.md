- Delete `bower.json`
- Delete `index.js` from project root.
- Delete `project/app/index.html`
- Delete `./bower_components`
- Delete `availity.json`
- Remove Gulp dependency from `package.json`
- Remove `./node_modules`
- Rename all `.eslintrc` to `.eslintrc.yaml` or `.eslintrc.json`
- Delete `gulpfile.js`
- Delete `developer-config.js` since the name has changed to `workflow.js` and also format has changed.  Please see the [availity-workflow@v2](https://github.com/Availity/availity-workflow/tree/feature/v2) documentation to view all options for `workflow.js`.
- Update `devDependencies`

```json
"devDependencies": {
  "angular-mocks": "^1.6.2",
  "availity-workflow": "^2.0.0-rc.6",
  "availity-workflow-angular": "^2.0.0-rc.6",
  "babel-eslint": "^7.2.3",
  "cross-env": "^3.1.4",
  "eslint": "^3.19.0",
  "eslint-config-availity": "^2.1.0",
  "eslint-plugin-react": "^6.10.3"
}
```

- Update `dependencies`

```json
"dependencies": {
  "angular": "^1.6.2",
  "angular-animate": "^1.6.2",
  "angular-sanitize": "^1.6.2",
  "angular-shims-placeholder": "^0.4.8",
  "angular-ui-mask": "^1.8.7",
  "angular-ui-router": "^0.4.2",
  "angular-velocity": "^0.3.1",
  "animate.css": "^3.5.2",
  "availity-angular": "^2.0.0",
  "availity-uikit": "^2.0.2",
  "bootstrap": "^3.3.7",
  "jquery": "^3.1.1",
  "lodash.merge": "^4.6.0",
  "moment": "^2.17.1",
  "ng-showdown": "1.1.0",
  "select2": "^3.5.2-browserify",
  "tracekit": "^0.4.4",
  "velocity-animate": "^1.4.2"
}
```

- Update npm scripts

```json
"scripts": {
  "start": "av start",
  "test": "av test",
  "test:debug": "av test --watch",
  "lint": "av lint",
  "help": "av help",
  "build": "av release",
  "production": "cross-env NODE_ENV=production av release",
  "staging": "cross-env NODE_ENV=staging av release"
}
```

- Add plugin to `package.json`

```json
"availityWorkflow": {
  "plugin": "availity-workflow-angular"
}
```

- Run `npm install`
- Rename `module.js` to `app-modules.js` and match file contents like [availity-toolkit/project/app/app-module.js](https://github.com/Availity/availity-toolkit/blob/master/project/app/app-module.js)
- Convert all import/require of `./module` to `import app from 'app-module'`;
- **Optional**: Start converting your code to ES6
    - [Lebab - Command line](https://github.com/lebab/lebab)
    - [Lebab - Visual Studio Code ](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-lebab)    
    - [Lebab - Atom](https://github.com/ga2mer/atom-lebab)
    - [Lebab - Sublime](https://github.com/inkless/lebab-sublime)
- Modify `index.js` to use proper importing and Angular initializing with ES6 syntax

```js
import 'jquery';
import 'bootstrap';
import 'availity-uikit';
import 'moment';
import 'tracekit';
import 'angular';
import 'angular-sanitize';
import 'angular-animate';
import 'bootstrap-datepicker';
import 'velocity-animate';
import 'velocity-animate/velocity.ui';
import 'select2';
import 'angular-ui-mask';

import { availity, availityUi, availityConfig } from 'availity-angular';
import uiRouter from 'angular-ui-router';
import shims from 'angular-shims-placeholder';

// Look ma no 'stings
app.addModules([
  availity,
  availityUi,
  availityConfig,
  uiRouter,
  shims
]);

```
- Rename `specs.js` to `specs-bundle.js` and update the files contents to match [availity-toolkit/project/app/specs-bundle.js](https://github.com/Availity/availity-toolkit/blob/master/project/app/specs-bundle.js)
- Delete `vendor.js` but before doing so move all 3rd party references to `index.js`.  `availity-workflow v2` automatically bundles 3rd party libs from `node_modules` folder in a vendor bundle when building assets for `staging` or `production`.
- **Caution**: If the app appears to do nothing then try restoring old hash prefix:
```js
  appModule.config(['$locationProvider', function($locationProvider) {
    $locationProvider.hashPrefix('');
  }]);
```
- Block UI is now integrated.  Inject `avBlockManager` instead of `blockUI`.  

```js
const block = avBlockManager.get('avBlock');
block.start();

```

- Templates imported with extension `*.html` will return the cache key to the template and should be used for `templateUrl` configurations:

```js
import disclaimer from './disclaimer.html';

...

$stateProvider
.state('home', {
  url: '/show',
  templateUrl: disclaimer,
  controller: AppController
});
```
For `ng-include`, we recommend not harding template paths in the HTML.  Instead, add the cache key in `$scope` which can then be referenced by `ng-include`:

```js
import disclaimer from './disclaimer.html’;
// add returned template cache key to scope or view model
$scope.vm.template = disclaimer;
```
```html
// use cache key instead of hard code path
<div ng-include=“vm.template"></div>
```

- Templates imported with extension `*.htm` will  return the template string and should be used with `template` configurations:

```js
import disclaimer from './disclaimer.htm';

...

$stateProvider
.state('home', {
  url: '/show',
  template: disclaimer,
  controller: AppController
});
```
- `AvApiResource` configuration changed.  Makes sure to update all code extending from this class with new configuration:

```js
new AvApiResource({
  path: '/api/sdk/platform',
  name: '/disclaimers'
}));
```
- Change name of directive from `avHasPermission` -> `avHidePermission`
- `avBreadcrumbs`is not included in `availity-angular v2`

