# Aurora SDK docs

## SDK tools
- lua-preproc: basic lua "preprocessor", support for #include filename => keep the app files as 1 executable  
<del>TODO recursive #include</del><ins>#include is recursive!</ins>

## Files on disk
- [[<del>info</del><ins>aInfo</ins>|disk info]]
- other files on disk (app executable, images, ...)

## APIs available for use by OS and apps
- [[aFile|aFile API]]
- [[aUtil|aUtil API]]
- [[argparser|argparser API]]
- [[base64|base64 API]]
- [[img|img API]] (it's a thing)

## app table for apps
- execPath: path to directory with app files, apps/\<app id\>
- dataPath: app data path... appdata/\<app id\>

## how to make game
- see [[how to make game]]