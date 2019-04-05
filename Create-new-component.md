- Only create new component when it's make sense to create one.
- Define make sense: 
    + Some part of the code was reused > 2 time, avoid copy-paste.
    + Have general purpose/idea what is the component about.

Instructions:
1. Create new folder for the component. Folder name is component name. Full lowercase.

    If component is child component, create folder inside parent folder.
    For example: `carousel`

2. Create `ComponentName.tsx` inside that directory. [Capitalized text]

3. Write unit test under that directory, file named `[ComponentName][.spec][.ts/x]`

4. Create stylesheet file if necessary, file named `componentName.scss` [Camelcase text]

5. Try to use partial variable / mixins from config. Import stylesheet in component ts file

6. Type definition for component should be written as well inside the component if it's short. If it's long, create new file name `types.ts` and define your typing there.
