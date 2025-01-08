Does openXR support stereo video by rendering 2 eyes' views separately?

Yes, **OpenXR supports stereo video rendering by rendering views for each eye separately**. This capability is fundamental to achieving stereoscopic 3D rendering, which is a core requirement for VR and AR experiences.

---

### How OpenXR Handles Stereo Rendering:
1. **View Configuration**:
   - OpenXR supports **`XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO`**, which defines a stereo configuration with two views—one for the left eye and one for the right eye.

2. **Separate View Matrices**:
   - Each eye has its own **view matrix** (position and orientation of the camera) and **projection matrix** (field of view and perspective).
   - OpenXR applications query these matrices using the `xrLocateViews` function.

3. **Render Targets**:
   - OpenXR allows you to create separate **swapchains** for each eye. These swapchains store the rendered images for each view, which the runtime composites and displays.

4. **Rendering Pipeline**:
   - The application renders the scene from the perspective of each eye using the respective view and projection matrices.
   - The left and right views are then submitted to OpenXR's runtime, which handles the composition and presentation to the headset.

---

### Stereo Video Rendering Workflow:

#### 1. Query View Configuration:
   - During initialization, request the `XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO` to set up stereo rendering.
   - The system will provide two views (one for each eye).

#### 2. Allocate Resources for Each Eye:
   - Create swapchains for each eye (or use a single swapchain with layers for both eyes).
   - Allocate depth buffers and color textures corresponding to each view.

#### 3. Render Each View:
   - For each frame:
     1. Call `xrLocateViews` to get the view and projection matrices for each eye.
     2. Render the scene for the left eye using the left eye's matrices.
     3. Render the scene for the right eye using the right eye's matrices.

#### 4. Submit Views:
   - Use `xrEndFrame` to submit the rendered views to the OpenXR runtime, specifying both eye textures.

---

### Benefits of Stereo Rendering in OpenXR:
- **Flexibility**: Developers can implement custom stereo rendering pipelines, including advanced techniques like multi-view rendering (rendering both eyes simultaneously).
- **Precision**: OpenXR's per-eye matrices enable precise control over the stereoscopic effect.
- **Standardization**: OpenXR provides a consistent API for stereo rendering across various hardware platforms, ensuring compatibility and performance.

---

### Considerations for Stereo Video:
- **Performance**: Stereo rendering requires rendering the scene twice (once for each eye), which doubles the computational cost. Techniques like **single-pass stereo** or **foveated rendering** can mitigate this.
- **Distortion Correction**: OpenXR runtimes typically handle lens distortion correction automatically, so you only need to provide undistorted eye views.

By leveraging OpenXR's stereo rendering features, you can create immersive VR applications that provide high-quality stereo video output for VR headsets.