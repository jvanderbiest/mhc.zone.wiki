# How to use translation files
* open the `xlf` file with a text editor like Notepad++ and translate each `<target>` element

# Adding a new language in the solution
Open `angular.json`
* add a new language into `projects` --> `mhczone` --> `i18n` --> `locales`
* add a new language into `projects` --> `mhczone` --> `architect` --> `xliffmerge` --> `options` --> `xliffmergeOptions` --> `languages`
* add the language in the `header-menu-component.ts` --> `languages` to make it visible in the UI

To build languages
* `npm run locale` will prepare the files
* `npm run prod-build` will create the build artifacts in the language folders