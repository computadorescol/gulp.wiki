545pm ....hago el npm audit fix 

consultas/web/profiles/contrib/open_social/themes/socialbase$ npm audit fix

npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue


npm WARN socialbase@1.0.0 license should be a valid SPDX license expression

added 2 packages from 1 contributor and updated 1 package in 6.258s

fixed 1 of 16 vulnerabilities in 6948 scanned packages

  2 vulnerabilities required manual review and could not be updated

  4 package updates for 13 vulns involved breaking changes

  (use `npm audit fix --force` to install breaking changes; or refer to `npm audit` for steps to fix these 

manually)


    	😄   	# y  corro el Gulp de nuevo ....SOLVED  !!!!!


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ gulp   

output : 

Deploy config file missing

 ###  y ahora si usa el gulpfile.js
 
[17:46:47] Using gulpfile ~/consultas/web/profiles/contrib/open_social/themes/socialbase/gulpfile.js

[17:46:47] Starting 'styles'...

[17:46:47] Starting 'styleguide'...

[17:46:47] Starting 'content'...

[17:46:47] Starting 'scripts'...

[17:46:47] Starting 'scripts-drupal'...

[17:46:47] Starting 'watch:icons'...

[17:46:47] 'watch:icons' errored after 27 ms

[17:46:47] Error: ENOSPC: System limit for number of file watchers reached, watch '/home/ubuntu40/consultas

/web/profiles/contrib/open_social/themes/socialbase/images/icons/'

    at FSWatcher.start (internal/fs/watchers.js:165:26)

    at Object.watch (fs.js:1274:11)

    at Gaze._watchDir (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules

/gaze/lib/gaze.js:289:30)

    at /home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/gaze/lib

/gaze.js:358:10

    at iterate (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/gaze/lib

/helper.js:52:5)

    at Object.forEachSeries (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase

/node_modules/gaze/lib/helper.js:66:3)


    at Gaze._initWatched (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase

/node_modules/gaze/lib/gaze.js:354:10)

    at Gaze.add (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules

/gaze/lib/gaze.js:177:8)

    at new Gaze (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules

/gaze/lib/gaze.js:74:10)

    at gaze (/home/ubuntu40/consultas/web/profiles/contrib/open_social/themes/socialbase/node_modules/gaze/lib

/gaze.js:86:10)

[17:46:50] Finished 'scripts-drupal' after 3.21 s

[17:47:03] Finished 'content' after 15 s

[17:47:03] Finished 'scripts' after 16 s

[17:47:03] Finished 'styleguide' after 16 s

[17:47:06] Finished 'styles' after 18 s

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas/web/profiles/contrib/open_social/themes/socialbase$ 

ahora ya pudo ir al Sublime Text.... y cerrarlo y abrirlo de nuevo....
