In Augmented Reality development, there are two main approaches:

- Markerless AR (SLAM-based) – This uses Simultaneous Localisation and Mapping to understand the environment without predefined visual references. It tracks surfaces, planes, and features in real time to anchor digital content.

- Marker-based AR – This uses an image (a "marker") as a proxy or target. When the camera detects the marker, the 3D content is placed relative to it.

In this workshop, we will focus on the marker-based approach, specifically using 8th Wall, a powerful WebAR library that allows AR experiences to run directly in the browser—no app installation required.

- In the same folder, if the `index.html` create a new file `vite.config.js` with the following content

```js
// vite.config.js
import basicSsl from '@vitejs/plugin-basic-ssl'

export default {
  plugins: [
    basicSsl(),
  ],
}
```

- We also need to prepare the image that is going to be used as a target for the WebAR experience. Using an online resource [https://8thwallimagetarget.pratikmane.tech/](https://8thwallimagetarget.pratikmane.tech/) it is possible to generate the required JSON file and image needed for the marker. In this example, we are going to use the [Connected Environments Postcard Image Front](https://raw.githubusercontent.com/vsigno/publicResources/main/images/CE-Postcard.jpg). 

- Drop the image in the website, give the name `image-target-1` and press `Generate Image Target`. A series of images will be generated together with a JSON file. Download the zip and put the content in the `public` folder   

![Marker Generation](https://github.com/vsigno/01GlobeAR/blob/main/assets/img/wall-marker2.jpg)

> [!TIP]
> Any project structure will work; it is a good practice to organise the image targets in a dedicated folder. This makes your project cleaner and easier to extend if you add more targets later. In this workshop, we will place the image markers in `public/image-targets/`

- Open the `index.html` file and change the content with

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <link rel="icon" type="image/svg+xml" href="/vite.svg" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebAR</title>

  <script src="//cdn.8thwall.com/web/xrextras/xrextras.js"></script>
   <!-- <script src="./xr-standalone/xrextras.js"></script> -->
  <script data-preload-chunks="slam" src="./xr-standalone/xr.js"></script>
</head>

<body>
  <canvas id="camerafeed"></canvas>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

Changes include adding the two scripts in the head (the extras are used to facilitate button interaction and onboarding) and removing the div `app` in favour of using a canvas of id `camerafeed` where the camera feed will be rendered.

- update the `style.css` with 

```css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  font-family: system-ui, -apple-system, Helvetica, Arial, sans-serif;
  background: #000;   
  color: #fff;
}

body {
  min-height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

h1 {
  font-size: 1.6rem;
  font-weight: 500;
  text-align: center;
}
```

- and finally, we can change the `main.js`

```js
import './style.css'
import * as THREE from 'three';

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
    const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
    const material = new THREE.MeshStandardMaterial({ color: 0xff6600, metalness: 0.1, roughness: 0.6 });
    cube = new THREE.Mesh(geometry, material);
    cube.castShadow = true;
    cube.receiveShadow = true;
    anchor.add(cube)

    //add an ambient light and a directional light
    scene.add(new THREE.AmbientLight(0x404040, 5))
    const light = new THREE.DirectionalLight(0xffffff, 1)
    light.position.set(2, 1, 1)
    scene.add(light)
  }



// Places content over image target
  const showTarget = ({detail}) => {
    console.log(detail.name);
    // When the image target named is detected, show the 3D model.
    // This string must match the name of the image target in the JSON file.
    if (detail.name === 'target_1') {
      anchor.position.copy(detail.position)
      
 // Add vertical offset
  anchor.position.y += 0.2; // add space under the cube

      anchor.quaternion.copy(detail.rotation)
      anchor.scale.set(detail.scale, detail.scale, detail.scale)
      anchor.visible = true
    }
    
  }

  // Hides the image frame when the target is no longer detected.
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
      imageTargetData: imageTargets, //need an array of JSON. This can be passed manually (e.g. ["./terget_1.json","./terget_2.json"]) or using the loadImageTargetsFromJson above
      disableWorldTracking: true // set true to skip SLAM if desired
    })


    XR8.addCameraPipelineModules([
      XR8.GlTextureRenderer.pipelineModule(),      // camera feed
      XR8.Threejs.pipelineModule(),                // Three.js scene
      XR8.XrController.pipelineModule(),           // tracking
       XRExtras.AlmostThere.pipelineModule(),       // browser support UI
       XRExtras.FullWindowCanvas.pipelineModule(),  // full-window canvas
       XRExtras.Loading.pipelineModule(),           // loading screen
       XRExtras.RuntimeError.pipelineModule(),      // runtime errors
      
      imageTargetPipelineModule(),                 // our module (cube-only)

      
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

// --- Utility: load image targets JSON (aligned to your schema) ---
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

We can now test the application. Start the `Vite` server if it is not already running using `npm run dev`

The WebAR app will try to access the camera of your laptop (allow the access if asked), and once the target image is in view, you should be able to see a cube appearing in its centre

![Cube marker](https://github.com/vsigno/01GlobeAR/blob/main/assets/img/cubear.jpg)