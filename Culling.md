## Frustum Culling
* https://fgiesen.wordpress.com/2012/08/31/frustum-planes-from-the-projection-matrix/
* http://www.cs.otago.ac.nz/postgrads/alexis/planeExtraction.pdf

## Mesh Shader Pipeline
1. Convert mesh to meshlet on load and save in content cache. Each meshlet has reference to the primitive.
2. Perform culling at the meshlet level, and append to culled list buffer for indirect execution. NOTE: We can also use a task shader for culling.
3. Visibility pass on all meshlets that pass culling. Rasterize and output primitive id/triangle id to visbuffer.
4. GBuffer pass using vis buffer as usual.

https://developer.nvidia.com/blog/introduction-turing-mesh-shaders/

Example of meshlet being used with visbuffer: https://github.com/microsoft/Xbox-GDK-Samples/blob/main/Samples/Graphics/VisibilityBuffer/VisibilityBuffer/readme_en-us.md