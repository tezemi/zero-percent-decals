# Change Log:

## 1.3.0
- Decals that already have a mesh no longer regenerate every time a scene is opened, improving performance.
- Made optimizations when generating decals in especially in scenes with lots of objects.
- Added a menu item, Tools -> Zero Percent Decals -> Regenerate All Decals, and a `Decal.GenerateAll()` method. Use these to update decals after changing the surfaces under them if needed.
- Bug fix: Decals created with a specific mesh collider now remember it after the scene is reloaded. Before this caused decals to always regenerate when using colliders.

## 1.2.0
- Changed project name to Zero Percent Decals.
- Bug fix: Decals now generate properly on rotated objects.
- Bug fix: Decals no longer share a mesh after their parent is duplicated. Decals that were already sharing a mesh will fix themselves when the scene is opened.

## 1.1.0
- Added a dropdown for selecting the decal source.
- Significantly improved performance of decals by making use of readonly mesh data and automatically excluding submeshes that don't intersect with the decal.
- Added a new static decal creation method that allows you to specify a specific decal source.

## 1.0.10
- Decals now generate using triangles from intersecting submeshindex, improving performance for combined meshes.

## 1.0.9
- Decals no longer try to generate using unreadable meshes.

## 1.0.8
- Removed debug messages.

## 1.0.7
- Added an additional methods for creating decals that let you specify mesh collider generation.

## 1.0.6
- Added an option to generate decals when they are intersecting with mesh colliders (as opposed to just renderers).

## 1.0.5
- Bug fix: Some static decal creation methods weren't properly setting the layer mask.

## 1.0.4
- Added additional methods for creating decals which let you specify a parent.
- Decals now generate on both MeshRenderers and SkinnedMeshRenderers.

## 1.0.3

- Added additional methods for creating decals which incorporate scale.
- Bug fix: Fixed issues with the max angle property.

## 1.0.2

- Bug fix: Added the meta file for the changelog so it would stop creating an error.

## 1.0.1

- Bug fix: Fixed the max angle not working properly against surfaces that have a rotation.

## 1.0.0

- Initial release
