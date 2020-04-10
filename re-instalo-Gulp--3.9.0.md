y   ahora corro Gulp ... y   

untu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulp
internal/modules/cjs/loader.js:670
    throw err;
    ^

   Error: Cannot find module 'gulp-pug'
	    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:668:15)
	    at Function.Module._load (internal/modules/cjs/loader.js:591:27)
	    at Module.require (internal/modules/cjs/loader.js:723:19)
	    at require (internal/modules/cjs/helpers.js:14:16)
	    at Object.<anonymous> (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/gulpfile.js:36:21)
	    at Module._compile (internal/modules/cjs/loader.js:816:30)
	    at Object.Module._extensions..js (internal/modules/cjs/loader.js:827:10)
	    at Module.load (internal/modules/cjs/loader.js:685:32)
	    at Function.Module._load (internal/modules/cjs/loader.js:620:12)


         2:30 pm          reinstalo gulp3.9.0 

open_social/themes/socialbase$  npm install gulp@3.9.0
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: please upgrade to graceful-fs 4 for compatibility with current and future versions of Node.js
npm WARN deprecated natives@1.1.6: This module relies on Node.js's internals and will break at some point. Do not use it, and update to graceful-fs@4.x.
npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

+ gulp@3.9.0
updated 2 packages and audited 1198 packages in 29.329s
found 7 vulnerabilities (1 low, 6 high)
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulpinternal/modules/cjs/loader.js:670
    throw err;
    ^

Error: Cannot find module 'gulp-pug'
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:668:15)
    at Function.Module._load (internal/modules/cjs/loader.js:591:27)
    at Module.require (internal/modules/cjs/loader.js:723:19)
    at require (internal/modules/cjs/helpers.js:14:16)
    at Object.<anonymous> (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/gulpfile.js:36:21)
    at Module._compile (internal/modules/cjs/loader.js:816:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:827:10)
    at Module.load (internal/modules/cjs/loader.js:685:32)
    at Function.Module._load (internal/modules/cjs/loader.js:620:12)
    at Module.require (internal/modules/cjs/loader.js:723:19)
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 

     
       

  comentario ;   If you have a package.json, you can install all the current project dependencies using:

npm install
