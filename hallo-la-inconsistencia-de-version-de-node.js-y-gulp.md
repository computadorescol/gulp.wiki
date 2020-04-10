ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm install --save-dev gulp@3.9.0

npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue

npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue

npm WARN deprecated graceful-fs@1.2.3: please upgrade to graceful-fs 4 for compatibility with current and future 

versions of Node.js

npm WARN deprecated natives@1.1.6: This module relies on Node.js's internals and will break at some point. Do not 

use it, and update to graceful-fs@4.x.

npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

+ gulp@3.9.0



updated 2 packages and audited 1198 packages in 7.211s

found 7 vulnerabilities (1 low, 6 high)

  run `npm audit fix` to fix them, or `npm audit` for details

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm audit

 fix

npm ERR! code ELOCKVERIFY

npm ERR! Errors were found in your package-lock.json, run  **npm install ** to fix them.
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
npm ERR!     /home/ubuntu40/.npm/_logs/2020-04-08T21_56_03_883Z-debug.log
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ sudo npm install gulp@3.9.0
[sudo] contraseña para ubuntu40: 
sudo: npm: orden no encontrada
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ sudo npm install --save-dev gulp@3.9.0
sudo: npm: orden no encontrada
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 

       La Solucion ....Tenia Que Tener Instlada El Cli ..Qoe Lo Borre Cuando Hice El Delete De Gulp...	Hace Unas Horas...
 jueves santo abril 9 de 2020  7am...    

buntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ npm install gulp-cli -g
/home/linuxbrew/.linuxbrew/bin/gulp -> /home/linuxbrew/.linuxbrew/lib/node_modules/gulp-cli/bin/gulp.js
+ gulp-cli@2.2.0
added 237 packages from 156 contributors in 22.112s
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulp
fs.js:39
} = primordials;
    ^

ReferenceError: primordials is not defined
    at fs.js:39:5
    at req_ (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/natives/index.js:143:24)
    at Object.req [as require] (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/natives/index.js:55:10)
    at Object.<anonymous> (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/graceful-fs/fs.js:1:37)
    at Module._compile (internal/modules/cjs/loader.js:1147:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1167:10)
    at Module.load (internal/modules/cjs/loader.js:996:32)
    at Function.Module._load (internal/modules/cjs/loader.js:896:14)
    at Module.require (internal/modules/cjs/loader.js:1036:19)
    at require (internal/modules/cjs/helpers.js:72:18)
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulp init
fs.js:39
} = primordials;
    ^

ReferenceError: primordials is not defined
    at fs.js:39:5
    at req_ (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/natives/index.js:143:24)
    at Object.req [as require] (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/natives/index.js:55:10)
    at Object.<anonymous> (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/graceful-fs/fs.js:1:37)
    at Module._compile (internal/modules/cjs/loader.js:1147:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1167:10)
    at Module.load (internal/modules/cjs/loader.js:996:32)
    at Function.Module._load (internal/modules/cjs/loader.js:896:14)
    at Module.require (internal/modules/cjs/loader.js:1036:19)
    at require (internal/modules/cjs/helpers.js:72:18)



Solution: Either upgrade to gulp 4 or downgrade to an earlier node..

.https://stackoverflow.com/questions/55921442/how-to-fix-referenceerror-primordials-is-not-defined-in-node

             Downgrading node to v11.15.0 did the trick. – Terje Norderhaug May 1 '19 at 1:

este es un largo post..muy interesante ya que node.js acapara la atencion  de los developers porque es un servidor 
de gran importancia..

I tried with node v10.x and gulp v3.x, then the magic happened 

otro comentario :

Gulp 3.9.1 doesn't work with Node v12.x.x, and if you upgrade to Gulp 4.0.2, you have to completely change gulpfile.js with the new Syntax (Series & Parallels).

 So your best bet is to DOWNGRADe to Node V 11.x.x, 
 the 11.15.0 worked fine for me. By simply using the following code in terminal:

                   nvm install 11.15.0

                    nvm use 11.15.0 #just in case it didn't automatically select the 11.15.0 as the main node.

		nvm uninstall 13.1.0

		npm rebuild node-sass

  estos pasos .....Will solve this issue:

	ReferenceError: primordials is not defined in node

