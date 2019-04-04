Component naming in general will follow [BEM syntax](http://getbem.com/introduction/).

General explanation:

1. Every className should come with `app-` prefix to avoid className conflict with other libraries.
   - For example a modal className suppose to be `app-Modal`
   - After default prefix, component name should be in full capitalized, for example component *Foobar* should be `app-Foobar` instead of `app-foobar`.
   - In case child component is too nested, to avoid `app-ParentComponent__wrapper_innerWrapper__YourComponent`. Try to come up with unique component name with prefix. for example `app-YourComponent`.

2. Child element should come with after parent className, adding double underscore `__`. For example: `app-Foo` has `icon` as child component, icon className should be `app-Foo__icon`... In case the className is too long because of nested component. Try solution above.

3. Every component className should come with general meaning. For example: avoid `app-Test`, the general meaning should come from purpose of your component. Classname should bring general ideas and unique.

4. For user-defined constant:
   - If that constant gonna be reused a lot: define it in global variables, for example `font-size`
   - If that constant is popular. 1px for border-width, width 100% can be ignored.
   - *ALL* other constant, `padding: 14px`. `14px` should come with local variable on top of SCSS file. `$thisComponentPaddingSize: 14px` for example
