You will need a 3D Repo fork of ASSIMP as we have done some modifications to enable optimisations necessary for web-based rendering of 3D models.

1. Clone [3D Repo fork of Assimp](https://github.com/3drepo/assimp)
2. Switch branch to `multipart`
3. Compile with CMake

## Windows
When building using CMake GUI, firstly make sure to select x64 compiler and secondly disable `ASSIMP_ENABLE_BOOST_WORKAROUND` variable and instead use +Add Entry button on the right-hand side to include
- Name: `BOOST_ROOT`
- Type: `PATH`
- Value: `c:\local\boost_1_58_0\` (or wherever your boost is located)

See also [http://assimp.sourceforge.net/lib_html/cmake_build.html](http://assimp.sourceforge.net/lib_html/cmake_build.html)

To be able to compile Assimp Tools, you also need to install [DirectX SDK](http://www.microsoft.com/en-gb/download/details.aspx?id=6812). If you have Microsoft Visual C++ 2010 Redistributable, make sure to uninstall it from Programs and Features first.

4. Once CMake generated the necessary configuration, go to the specified output folder and run Assimp.sln and compile using Visual Studio. You might want to generate x64 Release as well as Debug versions.
