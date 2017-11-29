### Configuration

Select a __[Release](https://github.com/GeosoftInc/gxc/releases)__ and download the compressed release file, which includes all Geosoft GX Source code and GX language header files. Extract to a folder (e.g. ___c:\geosoft_gxc\gxc-9.3___) on your system. This will contain the following sub-folders:

   | Folder | Content |
   |:------:| ------- |
   | ___examples___ | Source code for all Geosoft GXs |
   | ___include___ | GX language header files (___.gxh___) |
   | ___tools___ | extra tools for working with GXs |

The ___gxc.exe___ and ___grc.exe___ files are included in the standard Geosoft desktop (Oasis montaj) installation and can be found in the ___C:\Program Files\Geosoft\Desktop Applications 9\bin___ folder.  You should include this folder in your PATH so the compilers can be resolved from the command line. And you must set the INCLUDE environment variable to point to the include folder.  

For example:

```
set include=%include%;c:\geosoft_gxc\gxc-9.3\include
set path=%path%;"C:\Program Files\Geosoft\Desktop Applications 9\bin"
```