Most beautifule rendering of molecules is done using [QuteMol](https://sourceforge.net/projects/qutemol/) it has also [GitHub](https://github.com/zulman/qutemol).

Looks like this:

![Molecule rendered by Qute_Mol](https://user-images.githubusercontent.com/3408568/231823918-7acb5358-5f7e-4d84-b62a-b658fb3f43ad.png)


As described in the QuoteMol paper called "[**Ambient occlusion and edge cueing to enhance real time molecular visualization**](https://vcg.isti.cnr.it/Publications/2006/TCM06/)" the key is [Ambient Occlusion](https://developer.nvidia.com/gpugems/gpugems/part-iii-materials/chapter-17-ambient-occlusion) and  ***edge cueing***. 

* Implemeting real-time [Screen space ambient occlusion](https://lettier.github.io/3d-game-shaders-for-beginners/ssao.html) as a shader is not difficult. I have [my own version](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/sketches_SDL/OGL3/shaders/SSAO_frag.c) by it is probably buggy.
