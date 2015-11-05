First, you need to make sure you have the Boost library extracted in the C:\boost\boost_1_34_0 folder.

Second, be sure to include the following in your project setting:

Project > Horizon Properties

> Debugging

io/SimulationInput.xml io/v2.2-300targets.xml io/Model_Static.xml io

This is the input list to the Horizon main executable.  They are in the following order:

1.  Simulation file
2.  Target deck file
3.  Model file
4.  Output directory

> C/C++

include\lua5_1_2\src;include/luabind;Source;Test/cppunit/include;C:\boost\boost_1_34_0;

These files/folders need to be in your include directories.

> Preprocessor

WIN32;_DEBUG;_CONSOLE;_WINSOCKAPI_

If these are not in the _Preprocessor Definition _list, add them!

That should do it.  If you have additional issues, please let me know.

Here is some info from Steven regarding VS Community:

_Dr. Mehiel,_
 
_I was able to fix the boost library issue. There is a check for what version of visual studio you are on and there is a max version number. To fix it I just went to “c:\boost\boost_1_34_0\config\compiler\visualc.hpp” and changed #if (_MSC_VER > 1400) to #if (_MSC_VER > 1900). I also looked at using the most recent version of the boost library(1.59) but it threw compiler errors._
 
_I also needed to add “Source\horizon” in the C/C++ -> Additional Include Directories. With my install of VS2015 it attempt to use the include stdint.h, and then complained about a redefinition for some typedefs._
 
_Everything seems to be working in Debug mode but when running the Release version the multi-threaded stuff gives an exception. I know with v3 these things shouldn’t matter but if anyone else is interested in running v2.3 that should get them going for the most part._
 
_Steven_