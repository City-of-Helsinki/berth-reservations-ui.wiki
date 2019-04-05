Component naming in general will follow [BEM syntax](http://getbem.com/introduction/).

[BEM in practice](https://seesparkbox.com/foundry/bem_by_example)

General explanation:

1. Every className should come with `vene-` prefix to avoid className conflict with other libraries.
   - For example a modal className suppose to be `venel-modal`
   - After default prefix, component name should be in full lowercase, for example component *Foobar* should be `vene-foobar`.

2. Child element should come with after parent className, adding double underscore `__`. For example: `vene-foo` has `icon` as child component, icon className should be `vene-foo__icon`

3. Every component className should come with general meaning. For example: avoid `vene-test`, the general meaning should come from purpose of your component. Classname should bring general ideas and unique.

4. For user-defined constant:
   - If that constant gonna be reused a lot: define it in global variables, for example `font-size`
   - If that constant is popular. 1px for border-width, width 100% can be ignored.
   - *ALL* other constant, `padding: 14px`. `14px` should come with local variable on top of SCSS file. `$thisComponentPaddingSize: 14px` for example
