### Module Unification Migration Plan

Once `dangerously-set-unified-resolver` gets merged into `ember-resolver`, Ember apps will continue to work using a mix of the old and new file layouts as long as they have an `app/resolver.js` or `src/resolver.js` file with the following content:

```js
import Resolver from 'ember-resolver';
export Resolver;
```
The default `addon/index.js` export of the resolver will be a class which tries to resolve using the old Ember Resolver and then falls back to the new module-unification implementation. When users are finished migrating, they can change that file to `ember-resolver/turbo` to remove all calls to the old Ember Resolver, for exampel:

```js
import Resolver from 'ember-resolver/turbo';
export Resolver;
```

The `resolve.js` file can line in `app/resolver.js` or `src/resolver.js` while migrating.


## expandLocalLookup

Let's imagine a component called `my-input` which has a private, locally looked-up component called `my-button`. Local lookup currently works in the `dangerously-set-unified-resolver` as follows.

1. Ember calls `expandLocalLookup('component:my-input', 'template:my-app/templates/src/ui/components/my-input/template/hbs')` and gets a return value of  `component:/my-app/components/my-input/my-button`. 
2. Ember passes that return value to the `resolve` method without the 2nd `source` parameter, ie. `resolve(`component:/my-app/components/my-input/my-button`, undefined)`.
3. The resolver uses the RequireJSRegistry to lookup this path under `/my-app/src/ui/components/my-input/my-button/component`.

Long term, we want to get rid of the call to local lookup and instead pass the source as a second parameter to `resolve`. So a call to `resolve('component:/my-app/components/my-input/my-button', 'template:my-app/templates/src/ui/components/my-input/template/hbs')`, would resolve to the same require.js path. Also, the format of the source seems very specific to how it's generated in Ember and we want to move to passing the absolute specifier for the source instead, for example:

```js
`resolve('component:/my-app/components/my-input/my-button', 'template:/my-app/components/my-input')`
```

### Demo App

This is a demo app which has a mix of files in the module-unification and legacy file structures: https://github.com/201-created/--new-app-blueprint/tree/glimmer-resolver

### Issues

 * template only private components do not work. (local lookup)