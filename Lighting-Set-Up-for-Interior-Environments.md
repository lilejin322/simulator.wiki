This document will describe how to set up lighting for environments that do not receive exterior lighting.

## <a id="getting-started"></a>Getting Started [top](#top)

#### <a id="light-layers-what-are-they"></a>Light Layers: What are they ?

Unity provides us with tools that allow us to set up lights that only affect meshes specified to receive light from those light sources. This opens up the possibility to exclude exterior lighting from interiors and bake Mixed Lighting for higher quality visuals when running the simulator. This is especially useful when creating interior environments.

#### <a id="light-layers-how-do-we-use-them"></a>Light Layers: How do we use them ?

The SVL simulator is already setup to employ [Light Layers](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.1/manual/Light-Layers.html) but you will need to do some extra preparation to use them. This includes proper setup of the interior post-processing volume, lights, meshes and then baking the lighting. To do this, you must be in [Developer Mode](Developer-Mode).

## <a id="interior-environment-setup"></a>Interior Environment Setup [top](#top)

1.  Create an empty game object and name it LightingSetup (Right click in Hierarchy &gt; Create Empty) then zero out the transforms (Click the 3 dots on the right of the Transform section &gt; Reset). This is where you will place your rendering volumes, light probes and reflection probes and will help keep the hierarchy organized.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-directory-setup.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-directory-setup.png))

2.  Create a Box Volume (Right click in Hierarchy &gt; Volume &gt; Box Volume) and zero out the transforms. Adjust the position and size of the volume to contain your interior environment. Multiple volumes can be used. Place this inside your LightingSetup game object in the Hierarchy. Be sure to name it so that it is defined as an interior lighting post processing volume. Example: *NameOfEnvironment*PostProcessingVolumeInterior.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-interior-ppv.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-interior-ppv.png))

3.  Create a new Volume Profile (Assets &gt; Create &gt; Volume Profile). This Post-Processing Volume Profile will override the Simulator profile that is used at runtime for exterior lighting. Be sure to name it so that it is defined as an interior lighting post processing volume ex: *NameOfEnvironment*PostProcessingProfileInterior.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-ppv-profile.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-ppv-profile.png))

4.  Add your profile overrides for the interior (Select your *NameOfEnvironment*PostProcessingProfileInterior in the project view &gt; Add Override &gt; Select and adjust desired override).

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-add-overrides.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-add-overrides.png))

5.  Add a [Reflection Proxy Volume](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@6.7/manual/Reflection-Proxy-Volume.html) (Right click in Hierarchy &gt; Volume &gt; Select desired volume shape) and zero out the transforms. Be sure to name it so that it is defined as your interior environment reflection proxy volume. Example: *NameOfEnvironment*ReflectionProxyVolume.

6.  Add the Reflection Proxy Volume Script (Select your *NameOfEnvironment*ReflectionProxyVolume in the project view &gt; Add Component &gt; Search for and select Reflection Proxy Volume).

7.  Remove Box Collider and Volume components from the Reflection Proxy Volume asset. (Select your *NameOfEnvironment*ReflectionProxyVolume in the project view &gt; click the 3 dots on the right for each section &gt; Remove Component) Do not remove the Reflection Proxy Volume component.

8.  Move and adjust the size of the Reflection Proxy Volume asset to envelope the desired space in your interior.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-reflection-proxy.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-reflection-proxy.png))

9.  Add [Reflection Probes](https://docs.unity3d.com/Manual/class-ReflectionProbe.html) to the scene (Right click in Hierarchy &gt; Light &gt; Reflection Probe). This is vital to proper lighting for interior spaces. For environments requiring multiple reflection probes create an empty game object inside of the LightingSetUp game object, reset transforms and place your probes inside. Naming for reflection probes and reflection probe group should be descriptive ex: *NameOfEnvironment*ReflectionProbe.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-reflection-probes.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-reflection-probes.png)

10. Add the Reflection Proxy Volume asset to your Reflection Probes (Select your Reflection Probe &gt; Projection Settings Section &gt; Proxy Volume field &gt; add your Proxy Volume).

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-add-proxy-vol.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-add-proxy-vol.png))

11. Adjust the size of each Reflection Probe to the desired size for your interior space.

12. Add [Light Probes](https://docs.unity3d.com/Manual/LightProbes.html) to the scene (Right click in Hierarchy &gt; Light &gt; Light Probe Group). **This step is optional** but can improve the lighting fidelity for dynamic objects as they move through the environment. Place this inside your LightingSetup game object in the Hierarchy. Naming for the group should be descriptive ex: *NameOfEnvironment*LightProbeGroup.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-light-probes.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-light-probes.png))

## <a id="setting-up-the-lights"></a>Setting Up the Lights [top](#top)

1.  Add lights to your scene if none already exist and adjust settings for the desired visuals (Right click in Hierarchy &gt; Light &gt; choose the desired light)

2.  Select the light in the inspector and in the General dropdown change Mode to Mixed.

3.  Next set the Light Layer to Light Layer 7 (Expand More Options in General drop down by clicking the gear icon).

4.  If Shadows are enabled make sure that Link Light Layer is also enabled (Expand More Options in General drop down by clicking the gear icon).

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-lights.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-lights.png))

## <a id="static-mesh-setup"></a>Static Mesh Setup [top](#top)

1.  Set all meshes to Reflection Probe Static (Select mesh &gt; Top right "Static" drop down &gt; Reflection Probe Static).

2.  Set Rendering Layer Mask to Light Layer 7 (Select mesh &gt; Expand Mesh Renderer &gt; Expand Additional Settings &gt; Rendering Layer Mask).

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-mesh.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-mesh.png))

## <a id="dynamic-mesh-setup-top-dynamic-mesh-setup-data-toc-labeldynamic-mesh-setup"></a>Dynamic Mesh Setup [top](#top) {: \#dynamic-mesh-setup data-toc-label='Dynamic Mesh Setup'}}

1.  Set Rendering Layer Mask to Light Layer 7 (See above).
2.  If you have a vehicle that includes lights, those lights will need to be set to Light Layer 7 and Link Light Layer enabled (See above).

## <a id="bake-reflections-and-lighting-top-baking-the-lighting-data-toc-labelbaking-the-lighting"></a>Bake Reflections and Lighting [top](#top) {: \#baking-the-lighting data-toc-label='Baking the Lighting'}}

1.  Open the Lighting tab to access Unity's lighting options (Window &gt; Rendering &gt; Lighting).

2.  In the Scene section select your Lighting Settings asset. If you don't already have a Lighting Settings asset then create a new one using the button under the input field.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-lighting-window.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-lighting-window.png))

3.  Be sure that the Mixed Lighting Section has Baked Global Illumination checked and Lighting Mode is set to Baked Indirect.

4.  Adjust settings to match the quality expectations. For development purposes it's useful to have a draft version with lower quality settings and then a high quality version for final rendering.

5.  In the Environment section add the PostProcessingProfileInterior that you made earlier.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-environment-tab.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-environment-tab.png))

6.  Finally click the Generate Lighting. Once the lighting has finished processing click the Generate Lighting drop down and click Bake Reflection Probes.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lighting-for-interiors/lighting-for-interiors-bake-reflections.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lighting-for-interiors-bake-reflections.png))

7.  If you need to make changes to the lighting or the environment you will need to re-bake all lighting data.
