Most beautifule rendering of molecules is done using [QuteMol](https://sourceforge.net/projects/qutemol/) it has also [GitHub](https://github.com/zulman/qutemol)

Looks like this:

![Molecule rendered by Qute_Mol](https://user-images.githubusercontent.com/3408568/231823918-7acb5358-5f7e-4d84-b62a-b658fb3f43ad.png)

I think the key is using [Ambient Occlusion](https://developer.nvidia.com/gpugems/gpugems/part-iii-materials/chapter-17-ambient-occlusion) instead of direct point-light. Implemeting Screen space [ambient occlusion is not difficult](https://lettier.github.io/3d-game-shaders-for-beginners/ssao.html). I have [my own version](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/sketches_SDL/OGL3/shaders/SSAO_frag.c) by it is probably buggy.
