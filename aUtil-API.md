# aUtil
- aUtil.debug(str:string) - write debug message to .aurora/debug.log if debug enabled
- aUtil.centerX() -> number - return center X in terminal
- aUtil.centerY() -> number - return center Y in terminal
- aUtil.cwrite(str:string[, cy:number]) - write centered text, use cy to change Y of text
- aUtil.doFile_env(env:table, path:string, ...) -> ok:boolean, error message or data returned by file - execute file
- aUtil.doFile(path:string, ...) -> see aUtil.doFile_env - execute file with current env