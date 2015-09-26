You will need a 3D Repo fork of ASSIMP as we have done some modifications to enable optimisations necessary for web-based rendering of 3D models.

1. Clone [3D Repo fork of Assimp](https://github.com/3drepo/assimp)
2. Switch branch to `multipart`
3. Compile with CMake

When building using CMake GUI, make sure to disable ASSIMP_ENABLE_BOOST_WORKAROUND variable and instead use +Add Entry button on the right-hand side to include a path to your boost installation as BOOST_ROOT variable. 

See also [http://assimp.sourceforge.net/lib_html/cmake_build.html](http://assimp.sourceforge.net/lib_html/cmake_build.html)
