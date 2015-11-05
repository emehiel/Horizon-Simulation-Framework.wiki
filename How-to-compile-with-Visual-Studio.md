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

Here is some info from Steve regarding VS Community:
