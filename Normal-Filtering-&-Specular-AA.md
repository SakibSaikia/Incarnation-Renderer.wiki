Toksvig uses the shortening of normals as a measure of normal variation to reduce roughness. The results are quite washed out though. The method also doesn't play well with texture compression since compression can artificially modify normal lengths which is a key metric for this technique to work. https://developer.download.nvidia.com/whitepapers/2006/Mipmapping_Normal_Maps.pdf

Hill introduced the concept of Toksvig maps which doesn't require uncompressed normals at runtime since the modified roughness values are generated offline, and they compress well. However, this is tied to a particular BRDF (BlinnPhong in the link below) and a particular spec power. 
https://blog.selfshadow.com/2011/07/22/specular-showdown/

MJP uses a vMF (von Misses Fisher) distribution fitted to an averaged normal when generating normal maps. [A vMF is basically a normalized Spherical Gaussian (SG). SGs have common use as Spherical Radial Basis Functions (SRBF) and vMF is a good fit to represent NDFs since those need to be normalized].
The sharpness of the resulting vMF is converted back to roughness which is stored in the roughness map mip levels similar to Hill. 
https://blog.selfshadow.com/publications/s2013-shading-course/rad/s2013_pbs_rad_notes.pdf

Karis suggests a further improvement to the above where instead of a vMF fitted to the averaged normal (which doesn't have any physical basis), we instead generate a vMF NDF for each source texel, filter/convolve in vMF form, and then transform the result back to normal and roughness. In addition to convolution being more physically accurate than averaging, this also lets roughness modify the normal map as it does for normals modifying the roughness map. Karis also suggests mentions an errata on MJPs course notes. https://graphicrants.blogspot.com/2018/05/normal-map-filtering-using-vmf-part-3.html

Karis also shows us how to calculate a proper vMF fit for a NDF. https://graphicrants.blogspot.com/2018/05/von-mises-fisher-part-2.html