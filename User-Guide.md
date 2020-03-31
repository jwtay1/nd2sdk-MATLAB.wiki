## Quick start

1. Download and install the toolbox.
2. Create a new ND2reader object to read a file 'demo.nd2'
``` matlab
reader = ND2reader('demo.nd2');
```
3. Read and display the image at Z = 1 and T = 1
``` matlab
I = getImage(reader, 1, 1);
imshow(I, [])
```

