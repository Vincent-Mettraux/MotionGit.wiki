## Animation Files
Animation files are the text file that contain the relevent information of an animation. Depending on the tools being used, such as [Blender](https://www.blender.org), [Maya](http://www.autodesk.com/products/maya/overview), [Unreal Engin](https://www.unrealengine.com/what-is-unreal-engine-4) and many others, the resulting animation files will not follow the same format. 

Contrary to a regular text version control system where the only order of a file is the written order, and thus modifications are easily detected and checked for conflicts, a modification of an animation resulting in a modified line in the animation file. This modification could create a conflict (animating the same part of the object at the same time frame for example) that would not be picked up by a traditional vcs.

Since, due to the plethora of animation tools, there are many different animation files, we decided that using a standard animation format specific to motion git and convert from one format to another when working would be the best way.

This has the following advantages:
* as long as there exists a method to convert from the working format to the motion git format, the users can work on their animation tool of choice.
* if there is a need to add a new format due to the user working with a new tool, it would be simpler to create a new converter and plug it in the vcs rather than having to create a new set of methods specifically for that new format.
* increase in simplicity, increase in modularity, decrease in code maintenance


//ADD IMAGE

## Merging and Conflict Management

As stated before, contrary to a traditional vcs, extra steps must be taken when merging animation files to correctly manage conflicts. These conflict may arise when:
* different animation of the same bone in the same time frame
* different animation of the same object in the same time frame
* collision of different objects/bones 
* TODO find other possible problems

When merging, if the above conflicts arise, it is most likely that the vcs cannot resolve the conflicts. When this is the case, the conflicts must be resolved manually by selecting which animation will be used. However it is possible that artists may want to include some of these conflicts (collisions is the most probable one), so it must also be possible to add both of the animations into the merge rather than one or the other.
