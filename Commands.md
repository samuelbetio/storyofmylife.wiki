Third-party component sub-commands to be used from terminal. Modules below follow `component-<name>` naming convention. They should be install-able through npm:

    npm install -g component-<name>

And, once installed, they can be used like this:

    component name

You might also be interested in component builder plugins - they have [their own page](Custom-builds)

  - [graph](https://github.com/component/component-graph) - output a dependency graph
  - [compile](https://github.com/btknorr/component-compile) - pre-compile all your .ejs files to requirable js files. Sorry does not work on Windows :(
  - [shrinkwrap](https://github.com/code42day/component-shrinkwrap) - save and reload specific versions of the components
  - [npm-post-install](https://github.com/eldargab/component-npm-post-install) - Post-install script for npm(1) which makes a component to be a valid node module.
  - [serve](https://github.com/miscer/component-serve) - Development server that builds your components on every request.
  - [set](//github.com/jkroso/component-set) - add a dependency to your json
  - [render](//github.com/Frapwings/component-render) - Render html file from template file for component
  - [assets](//github.com/anthonyshort/component-assets) - Easily add all your scripts, styles, images and files to your component.json file
  - [size](//github.com/ianstormtaylor/component-size) - list the file sizes of all dependencies.
  - [outdated](//github.com/ianstormtaylor/component-outdated) - list outdated dependencies.
  - [update](//github.com/ianstormtaylor/component-update) - update outdated dependencies.
  - [bundle](/yields/component-bundle) - separate builds for multi page apps.
  - [testem](https://github.com/gingkoapp/component-testem) - configured local test runner on top of [testem](https://github.com/airportyh/testem).
  - [test](https://github.com/MatthewMueller/component-test) - minimal configuration component test runner supporting browser testing, phantomjs, and saucelabs.
  - [uninstall](https://github.com/kewah/component-uninstall) - uninstall dependencies from component.json.
  - [remove](https://github.com/kewah/component-remove) - remove files from component.json.
  - [generate](https://github.com/kewah/component-generate) - generator for component.
  - [link](https://github.com/camshaft/component-link) - symlink components between projects in development
  - [hint](https://github.com/wizcorp/component-hint) - linting tool for component projects and packages
  - [repo](https://github.com/code42day/component-repo) - backup installed components in a format compatible with registry