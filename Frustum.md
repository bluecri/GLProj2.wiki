## Frustum Object
<img src="https://i.imgur.com/beLt2Bk.png" width="500" height="400"></img>
###
***
### * Frustum sphere
* #### Use frustum sphere for light frustum culling
* #### If frustum sphere is in camera frustum, render it. Else, do not render.
###
***
### * Check OctreeElem is overlap with frustum
> #### If frustum is in octreeElem, recursively check children octreeElems again.
> #### If frustum is overlap with octreeElem, test all sphere in octreeElem &  recursively check children octreeElems 1 again.
> #### If frustum is not overlap, except octreeElem.