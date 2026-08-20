# ascii-heart

A 3D heart surface raymarched in real time and shaded in ASCII characters.

The surface is the Taubin heart, `(x² + 9/4·y² + z² − 1)³ − x²z³ − 9/80·y²z³ = 0`.
Each character cell casts a ray, brackets the sign change of that implicit
function, bisects for a clean silhouette, takes the gradient for a surface
normal, then lights it (Lambert + Blinn-Phong + a rim term) and quantises the
result to a character ramp and a 12-stop colour ramp.

Drag to spin. `beat` toggles the lub-dub. `ramp` cycles shading ramps.

Single self-contained file — no build, no dependencies.
