## making game
1. open shell
2. write some code
3. (optional) stick it through lua-preproc if you need --#include and stuffs
4. make an aInfo file
```lua
{
    sID = "gameidplsnocharsyoucantuseindirnames",
    sName = "full game name, *can* be ridiculously long",
    sExecute = "name of executable file, like 'main' or something",
}
```
## actually testing it
1. install game
    * just copy the files to the `apps` dir (apps/\<gameid\>) OR
    * copy the files to a disk, then do a Floppy Install
2. open the App Browser and play