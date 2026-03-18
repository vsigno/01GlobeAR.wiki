Data can be added to the globe manually, as shown in the previous step, or, more conveniently, by using a GeoJSON or CSV file.


> [!TIP]
> Both CSV and GeoJSON formats can be used as input data, and the [D3](https://d3js.org/) library can help further improve data styling and processing.

Since the datasets we need to load can be quite large, we must ensure that the data is fully received (or loaded from local storage) before continuing. To achieve this reliably, we can make the `initXrScene` function asynchronous simply by adding `async`


```js
const initXrScene = async ({scene, camera, renderer}) => {// Make the function async so we can await inside it
```

Then, before creating the `Globe`

```js
//Await the GeoJSON fetch
  const res = await fetch(
    'https://raw.githubusercontent.com/nvkelso/natural-earth-vector/refs/heads/master/geojson/ne_110m_admin_0_countries.geojson',
    { cache: 'no-store' } //do not store the data, always ask for it
  );
  if (!res.ok) throw new Error(`Failed to load countries: ${res.status}`);

  const countries = await res.json();

  //Continue only after data is ready
  console.log('[GeoJSON] features:', countries.features?.length);
```

The previous `Globe` example used an `ArcLayer`, while the current GeoJSON dataset is displayed through a `polygonsData` layer. Both layers can be active at the same time, allowing arcs, polygons, and other visual elements to coexist on the same globe

```js
 Globe = new ThreeGlobe()
  .globeImageUrl(globeIMG)
  .polygonsData(countries.features.filter(d => d.properties.ISO_A2 !== 'AQ'))
  .polygonCapColor(() => 'rgba(200, 0, 0, 0.6)')
  .polygonSideColor(() => 'rgba(0, 100, 0, 0.4)')
  .polygonStrokeColor(() => '#111')
  .polygonAltitude(feat =>Math.max(0.1, Math.sqrt(+feat.properties.POP_EST) * 1e-10))
  .arcsData(arcsData)
      .arcColor('color')
      .arcDashLength(0.4)
      .arcDashGap(4)
      .arcDashInitialGap(() => Math.random() * 5)
      .arcDashAnimateTime(2000)
  .onGlobeReady(()=>{
  console.log('Ready')
}
  )
```

For clarity, in this case we are going to comment out the `ArcLayer`

```js
  Globe = new ThreeGlobe()
  .globeImageUrl(globeIMG)
  .polygonsData(countries.features.filter(d => d.properties.ISO_A2 !== 'AQ'))
  .polygonCapColor(() => 'rgba(200, 0, 0, 0.6)')
  .polygonSideColor(() => 'rgba(0, 100, 0, 0.4)')
  .polygonStrokeColor(() => '#111')
  .polygonAltitude(feat =>Math.max(0.1, Math.sqrt(+feat.properties.POP_EST) * 1e-10))
  // .arcsData(arcsData)
      // .arcColor('color')
      // .arcDashLength(0.4)
      // .arcDashGap(4)
      // .arcDashInitialGap(() => Math.random() * 5)
      // .arcDashAnimateTime(2000)
  .onGlobeReady(()=>{
  console.log('Ready')
}
  )
```




![Globe GeoJson](https://github.com/vsigno/01GlobeAR/blob/main//assets/img/globegeojson.jpg)


the complete `main.js` of this step is the following

```js
import './style.css'
import * as THREE from 'three';
import ThreeGlobe from 'three-globe';

window.THREE = { ...THREE }; //this is needed to make THREE accessible to 8thWall

// --- Image Targets / Scene setup ---
const imageTargetPipelineModule = () => {
  THREE.ColorManagement.enabled = false

  let anchor, Globe

const initXrScene = async ({scene, camera, renderer}) => {// Make the function async so we can await inside it
    anchor = new THREE.Group() //the container for the model 3D
    scene.add(anchor)
    // Hide the anchor until image target is detected.
    anchor.visible = false

    
 //Await the GeoJSON fetch
  const res = await fetch(
    'https://raw.githubusercontent.com/nvkelso/natural-earth-vector/refs/heads/master/geojson/ne_110m_admin_0_countries.geojson',
    { cache: 'no-store' }
  );
  if (!res.ok) throw new Error(`Failed to load countries: ${res.status}`);

  const countries = await res.json();

  //Continue only after data is ready
  console.log('[GeoJSON] features:', countries.features?.length);
     
// Gen random data
    // const N = 20;

    // const arcsData = [...Array(N).keys()].map(() => ({
    //   startLat: (Math.random() - 0.5) * 180,
    //   startLng: (Math.random() - 0.5) * 360,
    //   endLat: (Math.random() - 0.5) * 180,
    //   endLng: (Math.random() - 0.5) * 360,
    //   color: ['red', 'white', 'blue', 'green'][Math.round(Math.random() * 3)]
    // }));




//Globe Images: https://commons.wikimedia.org/wiki/Category:Solar_System_Scope
let globeIMG='https://upload.wikimedia.org/wikipedia/commons/c/c3/Solarsystemscope_texture_2k_earth_daymap.jpg'
  Globe = new ThreeGlobe()
  .globeImageUrl(globeIMG)
  .polygonsData(countries.features.filter(d => d.properties.ISO_A2 !== 'AQ'))
  .polygonCapColor(() => 'rgba(200, 0, 0, 0.6)')
  .polygonSideColor(() => 'rgba(0, 100, 0, 0.4)')
  .polygonStrokeColor(() => '#111')
  .polygonAltitude(feat =>Math.max(0.1, Math.sqrt(+feat.properties.POP_EST) * 1e-10))
  // .arcsData(arcsData)
  //     .arcColor('color')
  //     .arcDashLength(0.4)
  //     .arcDashGap(4)
  //     .arcDashInitialGap(() => Math.random() * 5)
  //     .arcDashAnimateTime(2000)
  .onGlobeReady(()=>{
  console.log('Ready')
}
  )
  

//a container for the Globe to control scale and rotation
const globeContainer = new THREE.Group();
anchor.add(globeContainer);

// Apply rotation AFTER the object is added
globeContainer.add(Globe);
globeContainer.rotation.x = Math.PI / 2; 
globeContainer.scale.setScalar(0.003)


//add an ambient light and a directional light
    scene.add(new THREE.AmbientLight(0x404040, 5))
    const light = new THREE.DirectionalLight(0xffffff, 1)
    light.position.set(2, 1, 1)
    scene.add(light)
console.log(Globe);
  }
  

 

// Places content over image target
  const showTarget = ({detail}) => {
    console.log(detail.name);
    // When the image target is detected by the event listener, if the name is the one in the conditional, show 3D model.
    // This string must match the name of the image target in the JSON file.
    if (detail.name === 'target_1') {
      anchor.position.copy(detail.position)
      
 // Add vertical offset
  anchor.position.y += 0.5;

      anchor.quaternion.copy(detail.rotation)
      anchor.scale.set(detail.scale, detail.scale, detail.scale)
      anchor.visible = true
    }
    
  }

  // Hides the model when the image target is not visible.
  const hideTarget = ({detail}) => {
    if (detail.name === 'target_1') {
      anchor.visible = false
    }
      }

  const onStart = ({canvas}) => {
    const {scene, camera, renderer} = XR8.Threejs.xrScene()
    renderer.shadowMap.enabled = true
    initXrScene({scene, camera, renderer})
console.log(camera);

    XR8.XrController.updateCameraProjectionMatrix({
      origin: camera.position,
      facing: camera.quaternion,
    })
  }

  


  return {
    name: 'WebAR',
    onStart,
    listeners: [
      {event: 'reality.imagefound', process: showTarget},
      {event: 'reality.imageupdated', process: showTarget},
      {event: 'reality.imagelost', process: hideTarget},
    ],
  }
}

const onxrloaded = async () => {
  try {
    const imageTargets = await loadImageTargetsFromJson('./image-targets/target_1.json')
    console.log(imageTargets);



    XR8.XrController.configure({
      imageTargetData: imageTargets,//it needs to be an array of JSONs. This can be passed manually (e.g. ["./terget_1.json","./terget_2.json"]) or using the loadImageTargetsFromJson function
      disableWorldTracking: true // set true to skip SLAM if not used to improve performances
    })


    XR8.addCameraPipelineModules([
      XR8.GlTextureRenderer.pipelineModule(),      // camera feed
      XR8.Threejs.pipelineModule(),                // Three.js scene
      XR8.XrController.pipelineModule(),           // tracking
       XRExtras.AlmostThere.pipelineModule(),       // browser support UI
       XRExtras.FullWindowCanvas.pipelineModule(),  // full-window canvas
       XRExtras.Loading.pipelineModule(),           // loading screen
       XRExtras.RuntimeError.pipelineModule(),      // runtime errors
      
      imageTargetPipelineModule(),                 

      
    ])

    XR8.run(
      {canvas: document.getElementById('camerafeed'),
        allowedDevices: XR8.XrConfig.device().ANY
      })
  } catch (e) {
    console.error(e)
    XRExtras?.RuntimeError?.showRuntimeError?.()
  }
}

// Show loading screen before the full XR library has been loaded.
const load = () => { XRExtras.Loading.showLoading({onxrloaded}); }
window.XR8 ? onxrloaded() : window.addEventListener('xrloaded', onxrloaded, { once: true })

if (window.XRExtras) {
  load()
} else {
  window.addEventListener('xrextrasloaded', load, { once: true })
}

// --- Utility: load image targets JSON ---
async function loadImageTargetsFromJson(url) {
  const res = await fetch(url, { cache: 'no-store' })
  if (!res.ok) {
    throw new Error(`Failed to load image target JSON: ${url} (${res.status})`)
  }

  const raw = await res.json()
  const targets = Array.isArray(raw) ? raw : [raw]

  return targets.map((t) => {
    const geometry = t.properties || t.xrMetadata || null
    return {
      name: t.name,
      type: t.type || 'PLANAR',
      imagePath: t.imagePath,          
      metadata: t.metadata ?? {},      
      properties: geometry || undefined,
      xrMetadata: geometry || undefined,
      resources: t.resources,
      created: t.created,
      updated: t.updated,
    }
  })
}
```