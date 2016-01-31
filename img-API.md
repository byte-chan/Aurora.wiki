# img
- loadImage(path:string) -> parsed image
- drawImage(image, x:number, y:number) - draw image

## File format
Like paintutils images, but each pixel is 3 bytes:
- bgColor - 0-f, paintutils colors
- fgColor - 0-f, paintutils colors
- char