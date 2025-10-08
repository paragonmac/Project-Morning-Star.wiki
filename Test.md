<!doctype html>
<html>
  <head>
    <meta charset="utf-8"/>
    <title>Project Morning Star — 3D Terrain</title>
    <link href="https://unpkg.com/cesium/Build/Cesium/Widgets/widgets.css" rel="stylesheet"/>
    <style>html,body,#cesium{width:100%;height:100%;margin:0;}</style>
  </head>
  <body>
    <div id="cesium"></div>
    <script src="https://unpkg.com/cesium/Build/Cesium/Cesium.js"></script>
    <script>
      // If you use Cesium ion, set Cesium.Ion.defaultAccessToken = '...';
      const viewer = new Cesium.Viewer('cesium', {
        terrainProvider: await Cesium.CesiumTerrainProvider.fromUrl(
          'https://YOUR_TERRAIN_SERVER/tiles',   // or ionResource
          { requestVertexNormals: true }
        ),
        baseLayerPicker: true, timeline: false, animation: false
      });

      // Optional: drape your SAR backscatter as an imagery layer
      // (e.g., Sentinel-1 or Venus FMAP mosaic tiles)
      viewer.imageryLayers.addImageryProvider(
        new Cesium.UrlTemplateImageryProvider({
          url: 'https://YOUR_TILE_SERVER/{z}/{x}/{y}.png'
        })
      );

      // Fly to AOI
      viewer.camera.flyTo({ destination: Cesium.Cartesian3.fromDegrees(-60.0, 20.0, 1500000) });
    </script>
  </body>
</html>
