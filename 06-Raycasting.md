# 06 Raycasting

The [GeoJSON](https://geojson.org/) data usually contains much more than just geometry. It often includes additional attributes following a standard schema:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [125.6, 10.1]
      },
      "properties": {
        "name": "Dinagat Islands"
      }
    }
  ]
}
```

To access the additional information stored inside the GeoJSON data, the web application needs an interaction method called raycasting. 

>[!TIP]
> Raycasting works by projecting an invisible _ray_ from the camera through the point where the user taps or clicks on the screen, checking which 3D object the ray intersects first, and returning that object so that any attached data can be retrieved and displayed.

In this case, we are going to visualise the data in a `div` that will overlay the camera feed.

- in the `index.html` add after the `canvas` the following `div`

```html
<div id="infoBar" class="info-bar">Tap to see data</div>
```

- add a new stile in the `style.css`

```css
.info-bar {
  position: fixed;
  left: 50%;
  bottom: 20px;
  transform: translateX(-50%);
  z-index: 9999;

  max-width: 90%;
  padding: 12px 18px;

  background: rgba(20, 20, 20, 0.85);
  color: #fff;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
  font-size: 16px;
  font-weight: 500;
  line-height: 1.4;
  text-align: center;

  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.3);
  backdrop-filter: blur(6px);

  pointer-events: none; /* keeps taps working */
  user-select: none;
  transition: opacity 0.25s ease;
  opacity: 0.95;
}
```

- Create a new JavaScript file named `genericRaycaster.js` inside the `src` folder. This file can be used in other projects as well, so we will make it a reusable module that can be exported and imported wherever needed

```js
import * as THREE from 'three';

/**
 * Minimal generic raycaster for Three.js
 * Usage:
 *   const rc = enableGenericRaycaster({ renderer, camera, targets, onHit, onMiss });
 *   rc.update({ targets: newTargets }); // optional
 *   rc.dispose(); // optional
 */
export function enableGenericRaycaster({
  renderer,
  camera,
  targets,
  onHit,
  onMiss = () => {}
}) {
  let _renderer = renderer;
  let _camera   = camera;
  let _targets  = Array.isArray(targets) ? targets.filter(Boolean) : [targets].filter(Boolean);

  const raycaster = new THREE.Raycaster();
  const pointer   = new THREE.Vector2();

  const hasCanvas  = () => _renderer?.domElement instanceof HTMLCanvasElement;
  const hasCamera  = () => !!_camera;
  const hasTargets = () => _targets?.length > 0;

  function toNDC(ev) {
    const el = _renderer.domElement;
    const r  = el.getBoundingClientRect();
    const x  = (ev.changedTouches?.[0]?.clientX ?? ev.clientX) - r.left;
    const y  = (ev.changedTouches?.[0]?.clientY ?? ev.clientY) - r.top;
    pointer.x =  (x / r.width)  * 2 - 1;
    pointer.y = -(y / r.height) * 2 + 1;
  }

  function handle(ev) {
    if (!hasCanvas() || !hasCamera() || !hasTargets()) return onMiss(ev);
    toNDC(ev);
    raycaster.setFromCamera(pointer, _camera);
    const hits = raycaster.intersectObjects(_targets, true);
    if (hits.length) onHit(hits[0], ev);
    else onMiss(ev);
  }

  function add() {
    if (!hasCanvas()) return;
    const el = _renderer.domElement;
    el.style.touchAction = 'none';
    el.addEventListener('pointerup', handle, { passive: true });
    el.addEventListener('touchend',  handle, { passive: true });
    el.addEventListener('click',     handle, { passive: true }); // fallback
  }

  function remove() {
    if (!hasCanvas()) return;
    const el = _renderer.domElement;
    el.removeEventListener('pointerup', handle);
    el.removeEventListener('touchend',  handle);
    el.removeEventListener('click',     handle);
  }

  function update({ renderer, camera, targets } = {}) {
    if (renderer && renderer !== _renderer) {
      remove();
      _renderer = renderer;
      add();
    }
    if (camera)  _camera  = camera;
    if (targets) _targets = Array.isArray(targets) ? targets.filter(Boolean) : [targets].filter(Boolean);
  }

  function dispose() {
    remove();
    _renderer = _camera = null;
    _targets = [];
  }

  add();
  return { update, dispose };
}
```

to use it, in the `main.js` add the import definition

```js
import { enableGenericRaycaster } from './genericRaycaster.js';
```

- After declaring the variables `anchor` and `Globe`, add a reference to the `infoBar` div and a helper function that we will later use to update its text


```js
let anchor, Globe //aleady in the code

  // --- The HTML element to hold the data  ---
const infoBar = document.getElementById('infoBar');
const setInfo = (msg) => { if (infoBar) infoBar.textContent = msg; };
setInfo('Tap a country to see data'); // Set the default text at startup
```

- After creating the `Globe`, we need to add a new helper function, because the globe component does not automatically include the attribute data from the GeoJSON file.


```js
// --- GeoJSON data is not addedd automatically. Attach feature data to polygon meshes ---
const polyObjects = Globe.polygonsData(); // array of GeoJSON features
Globe.children.forEach((child, i) => {
  // Some children are groups; some contain meshes inside
  child.traverse(obj => {
    // Only attach data once per mesh
    if (obj.isMesh && !obj.userData.feature) {
      obj.userData.feature = polyObjects[i];
    }
  });
});
```

- Finally, we can add the script that calls the `enableGenericRaycaster` and updates the text inside the `infoBar` div. This block should be placed near the end of `initXrScene`, just after adding the ambient and directional lights, and before the function closing bracket.

```js
 //use the Raycaster form the genericRaycaster.js
const rc = enableGenericRaycaster({
  renderer,
  camera,
  targets: Globe, //set the target of the raycaster as single or array
  onHit: (hit /* or hits[] if returnAll:true */, ev) => {
    const h = Array.isArray(hit) ? hit[0] : hit;

    const objHit =
      h.object.__data ||
      h.object.userData?.feature ||
      h.object.parent?.__data ||
      h.object.parent?.userData?.feature;

      console.log(objHit);
      
      //properties depends on the GeoJson, see teh console
    if (objHit?.data?.properties) {
      const name = objHit.data.properties.ADMIN || objHit.data.properties.NAME || 'Unknown';
      const pop  = objHit.data.properties.POP_EST;
      setInfo(`Country: ${name} — Population ${Number(pop).toLocaleString()}`);
    } 
    
    else {
      setInfo(h.object.name || 'Selected object');
    }
  },
  onMiss: () => setInfo('Tap to see data'),
  options: {
    tapOnly: true,       // default true
    tapThreshold: 8,     // pixels, loosen a bit for mobile
    near: 0.01,
    far: 1000
  }
});
```


![Globe Raycasting](https://github.com/vsigno/01GlobeAR/blob/main//assets/img/globeraycast.jpg)


- The complete `main.js` for this step is the following

```js
import './style.css'
import * as THREE from 'three';
import ThreeGlobe from 'three-globe';
import { enableGenericRaycaster } from './genericRaycaster.js';

window.THREE = { ...THREE }; //this is needed to make THREE accessible to 8thWall

// --- Image Targets / Scene setup ---
const imageTargetPipelineModule = () => {
  THREE.ColorManagement.enabled = false

  let anchor, Globe
  
  // --- The HTML element to hold the data  ---
const infoBar = document.getElementById('infoBar');
const setInfo = (msg) => { if (infoBar) infoBar.textContent = msg; };
setInfo('Tap a country to see data'); // Set the default text at startup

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



 //use the Raycaster form the genericRaycaster.js
const rc = enableGenericRaycaster({
  renderer,
  camera,
  targets: Globe, //set the target of the raycaster as single or array
  onHit: (hit /* or hits[] if returnAll:true */, ev) => {
    const h = Array.isArray(hit) ? hit[0] : hit;

    const objHit =
      h.object.__data ||
      h.object.userData?.feature ||
      h.object.parent?.__data ||
      h.object.parent?.userData?.feature;

      console.log(objHit);
      
      //properties depends on the GeoJson, see teh console
    if (objHit?.data?.properties) {
      const name = objHit.data.properties.ADMIN || objHit.data.properties.NAME || 'Unknown';
      const pop  = objHit.data.properties.POP_EST;
      setInfo(`Country: ${name} — Population ${Number(pop).toLocaleString()}`);
    } 
    
    else {
      setInfo(h.object.name || 'Selected object');
    }
  },
  onMiss: () => setInfo('Tap to see data'),
  options: {
    tapOnly: true,       // default true
    tapThreshold: 8,     // pixels, loosen a bit for mobile
    near: 0.01,
    far: 1000
  }
});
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