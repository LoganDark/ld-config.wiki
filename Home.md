LD Config provides a couple helper classes that make creating Cloth config screens (that properly save to and load from config files) easier.

Features:
- Custom de/serialization
- Categories and stuff
- Data fixers and config versioning
- Pretty printed config file (it's still JSON though)
- It's super easy and quick to use

It's meant to get you working on your mod, rather than the specifics of its config screen, and also to prevent you from creating repetitive code like this mess:

```java
newConfigObject.maxPortalLayer = entryMaxPortalLayer.getValue();
newConfigObject.compatibilityRenderMode = entryCompatibilityRenderMode.getValue();
newConfigObject.doCheckGlError = entryCheckGlError.getValue();
newConfigObject.portalSearchingRange = entryPortalSearchingRange.getValue();
newConfigObject.longerReachInCreative = entryLongerReachInCreative.getValue();
newConfigObject.renderYourselfInPortal = entryRenderYourselfInPortal.getValue();
newConfigObject.activeLoading = entryActiveLoading.getValue();
newConfigObject.teleportationDebug = entryTeleportDebug.getValue();
newConfigObject.correctCrossPortalEntityRendering = entryCorrectCrossPortalEntityRendering.getValue();
newConfigObject.loadFewerChunks = entryLoadFewerChunks.getValue();
newConfigObject.multiThreadedNetherPortalSearching = entryMultiThreadedNetherPortalSearching.getValue();
newConfigObject.edgelessSky = entryEdgelessSky.getValue();
newConfigObject.reversibleNetherPortalLinking = entryReversibleNetherPortalLinking.getValue();
```

Check out [[Usage]] for instructions on how to get started!