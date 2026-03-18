The [Globe Component](https://github.com/vasturiano/three-globe) provides an efficient and lightweight way to visualise geospatial datasets directly on a 3D globe, using the WGS84 coordinate system for accurate geographic positioning.

Both CSV and GeoJson formats can be used as input data and [D3](https://d3js.org/) library can help to further improve the style and processing of the data.

We already installed the `three-globe` package, so we can start use it immediately in the `main.js`. 

The changes we need to make are:

- add the import statement at the top of the file 

```js
import ThreeGlobe from 'three-globe';
```

- comment out the simple cube

```js
// const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
// // const material = new THREE.MeshStandardMaterial({ color: 0xff6600, metalness: 0.1, roughness: 0.6 });
// cube = new THREE.Mesh(geometry, material);
// cube.castShadow = true;
// cube.receiveShadow = true;
// anchor.add(cube)
```
- add a data generator for the visualisation, just after the cube we just commented out

```js
  // Gen random data
    const N = 20;

    const arcsData = [...Array(N).keys()].map(() => ({
      startLat: (Math.random() - 0.5) * 180,
      startLng: (Math.random() - 0.5) * 360,
      endLat: (Math.random() - 0.5) * 180,
      endLng: (Math.random() - 0.5) * 360,
      color: ['red', 'white', 'blue', 'green'][Math.round(Math.random() * 3)]
    }));
```

- add the globe just after the data generator

```js
//Globe Images: https://commons.wikimedia.org/wiki/Category:Solar_System_Scope
let globeIMG='https://upload.wikimedia.org/wikipedia/commons/c/c3/Solarsystemscope_texture_2k_earth_daymap.jpg'
  const Globe = new ThreeGlobe()
  .globeImageUrl(globeIMG)
  .arcsData(arcsData)
      .arcColor('color')
      .arcDashLength(0.4)
      .arcDashGap(4)
      .arcDashInitialGap(() => Math.random() * 5)
      .arcDashAnimateTime(2000);
   

//a container for the Globe to control scale and rotation
const globeContainer = new THREE.Group();
anchor.add(globeContainer);

// Apply rotation AFTER the object is added
globeContainer.add(Globe);
globeContainer.rotation.x = Math.PI / 2; 
globeContainer.scale.setScalar(0.005)

```

The image target will now show the digital Globe


![Globe AR](https://github.com/vsigno/01GlobeAR/blob/main//assets/img/globearc.jpg)

The complete `main.js` is:

```js
import './style.css'
import * as THREE from 'three';
import ThreeGlobe from 'three-globe';

window.THREE = { ...THREE }; //this is needed to make THREE accessible to 8thWall

// --- Image Targets / Scene setup ---
const imageTargetPipelineModule = () => {
  THREE.ColorManagement.enabled = false

  let cube, anchor

  const initXrScene = ({scene, camera, renderer}) => {

    anchor = new THREE.Group() //the container for the model 3D
    scene.add(anchor)
    // Hide the anchor until the image target is detected.
    anchor.visible = false
      
    
    // Create a simple cube
    // const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
    // const material = new THREE.MeshStandardMaterial({ color: 0xff6600, metalness: 0.1, roughness: 0.6 });
    // cube = new THREE.Mesh(geometry, material);
    // cube.castShadow = true;
    // cube.receiveShadow = true;
    // anchor.add(cube)
  
    
    
  // Gen random data
    const N = 20;

    const arcsData = [...Array(N).keys()].map(() => ({
      startLat: (Math.random() - 0.5) * 180,
      startLng: (Math.random() - 0.5) * 360,
      endLat: (Math.random() - 0.5) * 180,
      endLng: (Math.random() - 0.5) * 360,
      color: ['red', 'white', 'blue', 'green'][Math.round(Math.random() * 3)]
    }));

//Globe Images: https://commons.wikimedia.org/wiki/Category:Solar_System_Scope
let globeIMG='https://upload.wikimedia.org/wikipedia/commons/c/c3/Solarsystemscope_texture_2k_earth_daymap.jpg'
  const Globe = new ThreeGlobe()
  .globeImageUrl(globeIMG)
  .arcsData(arcsData)
      .arcColor('color')
      .arcDashLength(0.4)
      .arcDashGap(4)
      .arcDashInitialGap(() => Math.random() * 5)
      .arcDashAnimateTime(2000);
   

//a container for the Globe to control scale and rotation
const globeContainer = new THREE.Group();
anchor.add(globeContainer);

// Apply rotation AFTER the object is added
globeContainer.add(Globe);
globeContainer.rotation.x = Math.PI / 2; 
globeContainer.scale.setScalar(0.005)



//add an ambient light and a directional light
    scene.add(new THREE.AmbientLight(0x404040, 5))
    const light = new THREE.DirectionalLight(0xffffff, 1)
    light.position.set(2, 1, 1)
    scene.add(light)
  }



// Places content over image target
  const showTarget = ({detail}) => {
    console.log(detail.name);
    // When the image target is detected by the event listener, if the name is the one in the conditional, show 3D model.
    // This string must match the name of the image target in the JSON file.
    if (detail.name === 'target_1') {
      anchor.position.copy(detail.position)
      
 // Add vertical offset
  anchor.position.y += 0.5; // add space under the cube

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
      imageTargetData: imageTargets, //it needs to be an array of JSONs. This can be passed manually (e.g. ["./terget_1.json","./terget_2.json"]) or using the loadImageTargetsFromJson function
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
window.XR8 ? onxrloaded(): window.addEventListener('xrloaded', onxrloaded, { once: true })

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