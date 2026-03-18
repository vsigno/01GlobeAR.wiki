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