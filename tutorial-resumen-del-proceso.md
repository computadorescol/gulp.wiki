VIERNES SANTO ABRIL 10..7AM.. EXPLICACION DE INDEX.HTMl y el proceso gulp..

al correr el comando gulp se hace la 'magia' cual es que gulp busca el file gulpfile.js y procede a ejecutar las 

tasks 

que va encontrando, una de ellas es cargar los archivos mencionados


 Using gulpfile ~/consultas/web/profiles/contrib/open_social/themes/socialbase/gulpfile.js

[17:46:47] Starting 'styles'...

[17:46:47] Starting 'styleguide'...

[17:46:47] Starting 'content'...

[17:46:47] Starting 'scripts'...

[17:46:47] Starting 'scripts-drupal'...

[17:46:47] Starting 'watch:icons


y luego hace la compilacion y crea el folder /dist y dentro de este esta el folder /molecules

y dentro de este  folder /molecules estan  TODOS  los .html y hay un index.html que tambien lo 

crea..automaticamente.

y en el index.html esta el <link  rel =css /.css>  , PERO  no es uno solo sino que cada extension .html 

tiene su etiqueta link.

asi :

  <link href="css/components/asset-builds/print.css"           type="text/css" rel="stylesheet" media="print">

        <link href="css/components/asset-builds/normalize.css" type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/fonts.css"     type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/buttons.css"   type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/forms.css"      type="text/css" rel="stylesheet" media="screen">


        <link href="css/components/asset-builds/scaffolding.css" type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/tables.css"     type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/type.css"       type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/utilities.css"  type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/badges.css"     type="text/css" rel="stylesheet" media="screen">

        <link href="css/components/asset-builds/alerts.css"     type="text/css" rel="stylesheet" media="screen">

eso es..!

vemos que no es un solo link sino mulltiples y eso es cada pagina html hay varios enlaces link.

el tutorial de bluuweb, es de aficionados en comparacion con esto. ya que solo presenta un solo <link> ja..!

 RESUMEN 

un comprimido resumen de los pasos para poner a funcionar Open Social (porque opensocial usa gulp 3)   son :

  1. instalar gulp version 3.9.0 
 
	2. instalar node version 11.15.0 

	3 instalar nvp para instalar la version de node.

	4. gulp v  para verificar que esta instalado 
           sino  entonces correr _npm install_ para descargar las depemdencies de package.json (este paso esta en el readme debajo de package.json pero hay que equivocarse varias veces antes de entender que hay que hacerlo. )

	5. run gulp  init desde folder /socialbase para coopiar el folder /asset a folder /dist

	6. run gulp....listo.
