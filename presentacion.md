estos son los pasos que segui para instlalar Gulp usando Opensocial en Sublime text.
yo tenia instalado node.js version 13.11.0 .
OPensocial uso la version 3 de Gulp .
por eso corria en el Terminal.
entonces hice un downgrading y descaergue la version 11.115.0 de npm.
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



