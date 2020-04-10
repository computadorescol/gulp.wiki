estos son los pasos que segui para instlalar Gulp usando Opensocial en Sublime text.

### tengo que explicar que tengo instalado OpenSocial como una distro de Drupal 8.x en un local environment usando Sublime Text.


yo tenia instalado node.js version 13.11.0 .
OPensocial uso la version 3 de Gulp .
por eso corria en el Terminal.
entonces hice un downgrading y descargue la version 11.115.0 de npm.
y la version 3.9.0 de Gulp.

aqui explico todo el proceso..

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ node -v
v13.11.0

             instalo gulp version para correr las task...


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm install gulp@3.9.0
npm WARN deprecated gulp-util@3.0.8: gulp-util is deprecated - replace it, following the guidelines at https://medium.com/gulpjs/gulp-util-ca3b1f9f9ac5
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: please upgrade to graceful-fs 4 for compatibility with current and future versions of Node.js
npm WARN deprecated natives@1.1.6: This module relies on Node.js's internals and will break at some point. Do not use it, and update to graceful-fs@4.x.
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

+ gulp@3.9.0
added 251 packages from 162 contributors in 36.655s

1 package is looking for funding
  run `npm fund` for details



   ╭────────────────────────────────────────────────────────────────╮
   │                                                                │
   │      New minor version of npm available! 6.13.7 → 6.14.4       │
   │   Changelog: https://github.com/npm/cli/releases/tag/v6.14.4   │
   │               Run npm install -g npm to update!                │
   │                                                                │
   ╰────────────────────────────────────────────────────────────────╯

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm fund
socialbase@1.0.0
└─┬ resolve@1.15.1
  └── url: https://github.com/sponsors/ljharb

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 

asi aparece en Sublime Text.en package.json ....pero en Terminal aun no aparece....

"devDependencies": {
    "autoprefixer": "^6.3.6",
    "bootstrap-sass": "^3.3.7",
    "css-mqpacker": "^5.0.1",
    "eslint": "^3.5.0",
    "gulp": "^3.9.0",
    "gulp-cached": "^1.1.0",
reinstalo gulp....y aqui ya aparece node_modules....pero no halla Gulp...

untu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm install gulp@3.9.0
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: please upgrade to graceful-fs 4 for compatibility with current and future versions of Node.js
npm WARN deprecated natives@1.1.6: This module relies on Node.js's internals and will break at some point. Do not use it, and update to graceful-fs@4.x.
npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

+ gulp@3.9.0
updated 1 package and audited 1198 packages in 28.132s
found 7 vulnerabilities (1 low, 6 high)
  run `npm audit fix` to fix them, or `npm audit` for details
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm audit fix
npm ERR! code ELOCKVERIFY
npm ERR! Errors were found in your package-lock.json, run  npm install  to fix them.
npm ERR!     Missing: autoprefixer@^6.3.6
npm ERR!     Missing: bootstrap-sass@^3.3.7
npm ERR!     Missing: css-mqpacker@^5.0.1
npm ERR!     Missing: eslint@^3.5.0
npm ERR!     Missing: gulp-cached@^1.1.0
npm ERR!     Missing: gulp-changed@^1.3.0
npm ERR!     Missing: gulp-cheerio@^0.6.2
npm ERR!     Missing: gulp-concat@^2.6.0
npm ERR!     Missing: gulp-connect@^5.0.0
npm ERR!     Missing: gulp-if@^2.0.1
npm ERR!     Missing: gulp-load-plugins@^1.3.0
npm ERR!     Missing: gulp-notify@^2.2.0
npm ERR!     Missing: gulp-plumber@^1.1.0
npm ERR!     Missing: gulp-postcss@^6.2.0
npm ERR!     Missing: gulp-prompt@^0.2.0
npm ERR!     Missing: gulp-pug@^3.0.4
npm ERR!     Missing: gulp-pug-inheritance@^0.1.1
npm ERR!     Missing: gulp-rename@^1.2.2
npm ERR!     Missing: gulp-rsync@0.0.6
npm ERR!     Missing: gulp-rucksack@^0.1.3
npm ERR!     Missing: gulp-sass@^2.3.1
npm ERR!     Missing: gulp-sass-lint@^1.1.1
npm ERR!     Missing: gulp-sourcemaps@^1.6.0
npm ERR!     Missing: gulp-svgmin@^1.2.2
npm ERR!     Missing: gulp-svgstore@^6.0.0
npm ERR!     Missing: jstransformer-markdown@^1.1.0
npm ERR!     Missing: node-sass-import-once@^1.2.0
npm ERR!     Missing: path@^0.12.7
npm ERR!     Missing: rsync@^0.5.0

npm ERR! A complete log of this run can be found in:
npm ERR!     /home/ubuntu40/.npm/_logs/2020-04-08T21_19_32_645Z-debug.log
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm audit 
npm ERR! code ELOCKVERIFY
npm ERR! Errors were found in your package-lock.json, run  npm install  to fix them.
npm ERR!     Missing: autoprefixer@^6.3.6
npm ERR!     Missing: bootstrap-sass@^3.3.7
npm ERR!     Missing: css-mqpacker@^5.0.1
npm ERR!     Missing: eslint@^3.5.0
npm ERR!     Missing: gulp-cached@^1.1.0
npm ERR!     Missing: gulp-changed@^1.3.0
npm ERR!     Missing: gulp-cheerio@^0.6.2
npm ERR!     Missing: gulp-concat@^2.6.0
npm ERR!     Missing: gulp-connect@^5.0.0
npm ERR!     Missing: gulp-if@^2.0.1
npm ERR!     Missing: gulp-load-plugins@^1.3.0
npm ERR!     Missing: gulp-notify@^2.2.0
npm ERR!     Missing: gulp-plumber@^1.1.0
npm ERR!     Missing: gulp-postcss@^6.2.0
npm ERR!     Missing: gulp-prompt@^0.2.0
npm ERR!     Missing: gulp-pug@^3.0.4
npm ERR!     Missing: gulp-pug-inheritance@^0.1.1
npm ERR!     Missing: gulp-rename@^1.2.2
npm ERR!     Missing: gulp-rsync@0.0.6
npm ERR!     Missing: gulp-rucksack@^0.1.3
npm ERR!     Missing: gulp-sass@^2.3.1
npm ERR!     Missing: gulp-sass-lint@^1.1.1
npm ERR!     Missing: gulp-sourcemaps@^1.6.0
npm ERR!     Missing: gulp-svgmin@^1.2.2
npm ERR!     Missing: gulp-svgstore@^6.0.0
npm ERR!     Missing: jstransformer-markdown@^1.1.0
npm ERR!     Missing: node-sass-import-once@^1.2.0
npm ERR!     Missing: path@^0.12.7
npm ERR!     Missing: rsync@^0.5.0

npm ERR! A complete log of this run can be found in:
npm ERR!     /home/ubuntu40/.npm/_logs/2020-04-08T21_25_55_427Z-debug.log
ubuntu40@u

  intento desde ubuntu asi ......sudo apt getr npm save dev gulp@3.9.0

y no ...dice que no halla..npm

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm install --save-dev gulp
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: please upgrade to graceful-fs 4 for compatibility with current and future versions of Node.js
npm WARN deprecated natives@1.1.6: This module relies on Node.js's internals and will break at some point. Do not use it, and update to graceful-fs@4.x.
npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

+ gulp@3.9.1
updated 2 packages and audited 1198 packages in 7.021s
found 7 vulnerabilities (1 low, 6 high)
  run `npm audit fix` to fix them, or `npm audit` for details
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulp --version

No se ha encontrado la orden «gulp», pero se puede instalar con:

sudo apt install gulp



