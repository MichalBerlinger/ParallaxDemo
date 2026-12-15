# ParallaxDemo

Example of combining an orthographic and a perspective camera in a 2D Unity game to get a good looking parallax effect.

The full write-up is on Game Developer (formerly Gamasutra):
[Combining Perspective and Orthographic Camera for Parallax Effect in 2D Game](https://www.gamedeveloper.com/programming/combining-perspective-and-orthographic-camera-for-parallax-effect-in-2d-game) (March 2016).

The technique comes from the development of Mimpi Dreams and was worked out together with Jaroslav Stehlik, who also prepared this example project.

## The idea

The usual Unity approaches to 2D parallax are:

- **One orthographic camera** plus a script that moves the layers. To make it look right, every object has to be scaled by its distance from the camera and positioned by hand, which is a lot of work.
- **One perspective camera** with layers placed in depth. Easy to set up, but sorting sprites gets harder, the main plane is no longer orthographic, and opaque objects need z-offsets against z-fighting, which then makes them move at slightly different speeds.

This project combines both:

- **Perspective cameras** render only the parallax layers (background and foreground), so the parallax comes for free from real depth.
- **An orthographic camera** renders the main plane: the character, platforms, puzzles.

![Parallax layers moving in the editor](Docs/Images/parallax-in-editor.gif)

## Camera setup

The parallax cameras are children of the main camera, so they move together with it.

![Camera hierarchy](Docs/Images/hierarchy.png)

| Camera | Clear Flags | Culling Mask | Projection | Clipping (near / far) | Depth |
| --- | --- | --- | --- | --- | --- |
| Main Camera | Don't Clear | Everything except `Parallax` | Orthographic | default | -1 |
| Parallax Camera Near | Depth Only | `Parallax` | Perspective | 0.01 / 10 | 0 |
| Parallax Camera Far | Solid Color (or any background) | `Parallax` | Perspective | 10 / 500 | -2 |

- **Culling masks** split the scene: every parallax object goes to the `Parallax` layer, everything else stays out of it.
- **Clipping planes** split the parallax objects between the two perspective cameras by their z. With the main camera at `z = -10`, objects with `z < 0` are rendered by the near camera (in front of the main plane) and objects with `z > 0` by the far camera (behind it).
- **Depth** sets the rendering order: far background, then the main plane, then the near foreground.

![Settings of the three cameras](Docs/Images/camera.png)

## Camera size and zoom

The field of view of the parallax cameras has to be derived from the orthographic size of the main camera. Then the plane at `z = 0` moves exactly with the main plane, and zooming and camera movement look natural. (Mimpi Dreams didn't do this, and it couldn't be fixed later without repositioning all the layers.)

![Orthographic and perspective camera views meeting at the z = 0 plane](Docs/Images/camera-view.png)

```
fieldOfView = 2 * atan(orthographicSize / distanceFromOrigin)   // in degrees
```

where `distanceFromOrigin` is the distance of the main camera from the `z = 0` plane.

If the main camera moves along z, the clipping planes are updated too, with `b = |mainCamera.z|`:

- far camera: near clip = `b`, far clip = main camera far clip
- near camera: near clip = main camera near clip, far clip = `b`

There are two ways to zoom, and they can be combined:

- move the main camera along z (the clipping planes get recalculated),
- change the orthographic size of the main camera (the field of view gets recalculated). This one looks more natural.

[`CameraParallax.cs`](Assets/Scripts/CameraParallax.cs) does all of this. It sets up the three cameras and recalculates the clipping planes and field of view every frame in `LateUpdate`. It also runs in edit mode.

## Editor workflow

Parallax layers are best tuned in Play mode, while moving the character and the camera as the player would. Changes made in Play mode are lost when you stop, so:

1. copy the edited object in Play mode,
2. stop Play mode and delete the original,
3. paste the copy and apply it to its prefab.

A prefab with a child named `content` makes this easy. Don't forget to put new objects in the `Parallax` layer (an editor utility can do that for you). Setting the layers up in Edit mode works as well.

![Parallax prefab with a content child](Docs/Images/parallax-prefab.png)

## Pros and cons

![Parallax in the game](Docs/Images/parallax.gif)

Pros:

- The basic setup is native Unity; a script is needed only for zoom.
- Better performance in our case.
- Parallax layers don't move, so they can be statically batched.
- Easy editor workflow: artists can tweak the layers themselves.

Cons:

- It can produce more draw calls.

Mimpi Dreams itself renders all the cameras into a render texture. This project shows the simplest setup, which you may need to adapt for your game.

## Update: how we do it today

This project shows the setup from 2016. In our current project (Unity 6, URP with the 2D Renderer) we no longer use extra cameras. The same effect is done with a single orthographic camera and URP Renderer Features:

- Parallax objects live on their own layers (`ParallaxBackground`, `ParallaxForeground`). These layers are removed from the renderer's layer mask, so the regular orthographic rendering skips them.
- One `ScriptableRendererFeature` per layer draws only that layer: the background before the transparent objects of the main plane, the foreground after them.
- Inside the pass, the camera's view and projection matrices are swapped for perspective ones, the layer is drawn, and the camera's own matrices are restored for the passes that follow.
- The field of view comes from the same formula as above, so the plane at `z = 0` still matches the main plane. Zoom only recalculates the field of view and the z-offset of the virtual perspective eye from the camera's orthographic size.
- The camera culls with its orthographic frustum, so it would drop parallax objects that are visible only in perspective. Setting `camera.cullingMatrix` to the (slightly enlarged) perspective one fixes that.

The core of the pass, in the Render Graph API:

```csharp
Matrix4x4 projectionMatrix = Matrix4x4.Perspective(fieldOfView, camera.aspect, camera.nearClipPlane, camera.farClipPlane);
projectionMatrix = GL.GetGPUProjectionMatrix(projectionMatrix, isYFlipped);

Matrix4x4 viewMatrix = cameraData.GetViewMatrix();
viewMatrix.SetColumn(3, viewMatrix.GetColumn(3) + new Vector4(0, 0, eyeOffsetZ, 0));

RenderingUtils.SetViewAndProjectionMatrices(cmd, viewMatrix, projectionMatrix, false);
cmd.DrawRendererList(parallaxLayerRendererList);

// back to the camera's own orthographic matrices
RenderingUtils.SetViewAndProjectionMatrices(cmd, cameraData.GetViewMatrix(),
    GL.GetGPUProjectionMatrix(cameraData.GetProjectionMatrix(), isYFlipped), false);
```

Why we prefer it:

- One camera: nothing to keep in sync between cameras, and no per-camera cost (in URP every camera has its own culling and render loop).
- Post-processing, 2D lights, render textures and screen captures all work on a single image.
- The perspective is just a matrix, so it is easy to bend. For example, our photo mode shifts the perspective eye sideways with an off-center frustum while the main plane stays in place.

## The example

[![Combination of orthographic and perspective camera in 2D game (video)](https://img.youtube.com/vi/ptdweDDyB8o/maxresdefault.jpg)](https://www.youtube.com/watch?v=ptdweDDyB8o)

- Open `Assets/example.unity`.
- Made with Unity 5.3.3f1.
- Thanks to Unity for the free assets from its platformer example.

Michal Berlinger
