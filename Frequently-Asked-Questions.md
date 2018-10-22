## What to do if I can't finish my task?
If you need to leave, or otherwise are not able to finish your entire task...
1. Make sure any DRCOG buildings you have merged are conflated into the OSM Data Layer.
2. Delete the DRCOG data layer (it may warn you there is still data to handle, click through).
3. Run the validation checker on your OSM Data Layer, address any problems, and upload.
4. On the tasking manager, insert a comment helpful to the next mapper, such as "imported buildings in northwest corner, but that's it" or similar - i.e. the next mapper will have to start from scratch with all the DRCOG buildings, so help them quickly figure out what has already been done.
5. That's it; it also helps to know that tasks automatically unlock after two hours so save often and check back to the tasking manager if a task is taking particularly long.

## There are more nodes than necessary in this DRCOG building, what should I do?
This is commonly referred to as over-noding - we have seen some of the DRCOG data having more nodes than necessary. Sometimes you can use the **Simplify way** (Shift+Y) function under the Tools menu. If it is a simple rectangular building, that should fix it. For more complex geometries you may have to manually delete enough nodes (or all extra nodes) to where either the Simplify way and/or the **Orthoganlize shape** (Q) returns the building to a nice shape with only the required number of nodes.