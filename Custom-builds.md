Component uses `component-builder` which supports plugins. They can be installed using npm:

    npm install component-<plugin>

And, once installed, they can be used during build by listing them as `--use` option parameters:

    component build --use component-<plugin>

Or if you prefer, they can be used directly with [builder.js](https://github.com/component/builder.js)

You might also be interested in some 3rd party component commands - they have [their own page](Commands) 

- [rschmukler/component-stylus-plugin](https://github.com/rschmukler/component-stylus-plugin) — Highly configurable stylus transpiler
- [deedubs/component-stylus](https://github.com/deedubs/component-stylus) - Configured stylus+nib compiler
- [segmentio/component-jade](https://github.com/segmentio/component-jade) — Jade transpiler for component
- [anthonyshort/component-string](https://github.com/anthonyshort/component-string) - Require files as strings, eg. templates.
- [jaredhanson/component-amd](https://github.com/jaredhanson/component-amd) - Require AMD modules as scripts
- [anthonyshort/component-coffee](https://github.com/anthonyshort/component-coffee) - Require CoffeeScript files as scripts
- [wryk/component-livescript](https://github.com/wryk/component-livescript) - Require LiveScript files as scripts
- [anthonyshort/component-sass](https://github.com/anthonyshort/component-sass) - Compile Sass files using node-sass
- [ericgj/component-hogan](https://github.com/ericgj/component-hogan) - Mustache transpiler for component (using Hogan)
- [segmentio/component-sass](https://github.com/segmentio/component-sass) — Sass transpiler for component
- [segmentio/component-json](https://github.com/segmentio/component-json) — Require JSON files as Javascript.
- [queckezz/component-roole](https://github.com/queckezz/component-roole) — Compile [Roole](http://roole.org) files
- [Wizcorp/component-uglifyjs](https://github.com/Wizcorp/component-uglifyjs) - [UglifyJS](https://github.com/mishoo/UglifyJS2) plugin for component-builder
- [Wizcorp/component-less](https://github.com/Wizcorp/component-less) - [LESS](https://github.com/less/less.js) transpiler for component-builder
- [Wizcorp/component-hint](https://github.com/Wizcorp/component-hint) - Linting tool for components projects and packages
- [segmentio/component-markdown](https://github.com/segmentio/component-markdown) - Compile Markdown templates and make them available as Javascript strings.
- [segmentio/component-html](https://github.com/segmentio/component-html) - Make HTML templates available as Javascript strings.
- [gingkoapp/component-minify](https://github.com/gingkoapp/component-minify) - Minify js/css output with uglify-js and clean-css
- [hkjels/component-autoprefixer](https://github.com/hkjels/component-autoprefixer) - Adds vendor-prefixes to your styles
- [Frapwings/component-jscoverage](https://github.com/Frapwings/component-jscoverage) - jscoverage plugin for component-builder
- [code42day/component-autoboot](https://github.com/code42day/component-autoboot) - automatically require boot module at the end of the output script
- [njpatel/component-react](https://github.com/njpatel/component-react) - component-builder module for transpiling React .jsx files
- [kazupon/component-regenerator](https://github.com/kazupon/component-regenerator) - facebook/regenerator plugin for component-builder
- [tetsuo/component-builder-hogan](https://github.com/tetsuo/component-builder-hogan) - hogan plugin for builder2
- [tetsuo/component-builder-jed](https://github.com/tetsuo/component-builder-jed) - jed plugin for builder2
- [tetsuo/component-builder-sass](https://github.com/tetsuo/component-builder-sass) - sass plugin for builder2