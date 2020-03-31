## Download and installation

1. Download and install the toolbox.
2. Go to https://www.nd2sdk.com/
   - If you are a new user, select "New user" and proceed to create a new account
   - Otherwise, log in to your account
3. Download the SDK files for your operating system
   - At time of writing (2020-03-13), **SDK v1.1.0.0** is available for 32-bit and 64-bit windows, and 64-bit Linux
4. Extract the zip file to a temporary directory
5. Navigate to the ``Nd2ReadSdkStatic 1.1.0.0\bin`` sub-directory. There should be a number of .DLL files in the directory.
6. In MATLAB, click on **Add-Ons** > **Manage Add-Ons**. Find the toolbox ("ND2 Reader") then click on the vertical ellipses "⋮" to expand the menu. Select **Open Folder**.
7. Navigate to ``nd2reader/ext`` and copy the following files:
   - Nd2ReadSdk.h   
   - nd2readsdk.dll
   - limfile.dll   
   - tiff.dll

## Quickstart

1. Make sure the toolbox has been installed
2. Create a new ND2reader object to read a file 'demo.nd2'
``` matlab
reader = ND2reader('demo.nd2');
```
3. Read and display the image at Z = 1 and T = 1
``` matlab
I = getImage(reader, 1, 1);
imshow(I, [])
```

