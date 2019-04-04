- Only create new component when it's make sense to create one.
- Define make sense: 
    + Some part of the code was reused > 2 time, avoid copy-paste.
    + Have general purpose/idea what is the component about.

Instructions:
1. Create new folder for the component. Folder name is component name. Full Capitalize.

    If component is child component, create folder inside parent folder.

2. Create `index.tsx` inside that directory.

3. Write unit test under that directory, file named `[Component_Name][.spec][.ts/x]`

4. Create stylesheet file if necessary, file named `_styles.scss`

5. Import that scss file to nearest parent `_styles.scss` so you can use all the global variable and mixin.
 If stylesheet file was import to the Ts component, try to use partial variable / mixins from config.

6. Type definition for component should be written as well inside the component if it's short. If it's long, create new file name `types.ts` and define your typing there.
