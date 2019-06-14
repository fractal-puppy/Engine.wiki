# Libraries

## MathGeoLib
It is now a separate project. You don't need to compile it every time you compile the Engine. It is a DLL so from scripts you simply need to include it's .h directory and the .lib that has the pointers to its methods.
You can either compile it in _Debug_ or in _Release_ Mode.
When compiled in _Release_ Mode for instance each frame of the Graveyard scene will take from 10 to 15ms less.

## ImGui
Also a DLL, will run faster if compiled in _Release_ Mode. Keep in mind that the code in _Release_ Mode might behave differently due to code optimizations.

## Recast
It is a static library. The Engine has the reference to its .lib. It will always be compiled with the same options than the Engine.

## SoLoud
WIP to make it either a static library or a DLL.

