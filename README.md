<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>OC Adventure Atlas</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link rel="manifest" href="manifest.json">
<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>

<style>
body {
margin: 0;
font-family: system-ui, Arial;
background: #0b1220;
color: white;
}

#map {
height: 55vh;
}

#panel {
padding: 10px;
}

.card {
background: rgba(255,255,255,0.06);
backdrop-filter: blur(10px);
border: 1px solid rgba(255,255,255,0.1);
padding: 14px;
border-radius: 14px;
margin-top: 10px;
}

button {
width: 100%;
padding: 12px;
margin-top: 10px;
border: none;
border-radius: 10px;
background: #22c55e;
color: white;
font-weight: 600;
}

.smallBtn {
background: #1f2937;
}
</style>

</head>

<body>

<div id="map"></div>

<div id="panel">
<h2>🌲 OC Adventure Atlas</h2>
<p>GPS tracking enabled</p>
<button onclick="startGPS()">📍 Start GPS Tracking</button>
<button class="smallBtn" onclick="toggleFollow()">🧭 Toggle Follow Mode</button>
</div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>

<script>

// ===============================
// TRAILS (SIMPLE CORE SET)
// ===============================
const trails = [
{ id:"blackstar", name:"Black Star Canyon", lat:33.8706, lng:-117.7275, distance:7.5, difficulty:"hard" },
{ id:"holyjim", name:"Holy Jim Falls", lat:33.6111, lng:-117.4862, distance:5.5, difficulty:"moderate" },
{ id:"whiting", name:"Whiting Ranch", lat:33.6706, lng:-117.6358, distance:8.0, difficulty:"easy" }
];

// ===============================
// MAP INIT (SATELLITE)
// ===============================
const map = L.map('map').setView([33.7, -117.75], 10);

L.tileLayer(
'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
{ maxZoom: 19 }
).addTo(map);

// ===============================
// GPS VARIABLES
// ===============================
let userMarker = null;
let watchId = null;
let followUser = true;

// ===============================
// START GPS TRACKING
// ===============================
function startGPS() {

if (!navigator.geolocation) {
alert("GPS not supported");
return;
}

watchId = navigator.geolocation.watchPosition(
pos => {

const lat = pos.coords.latitude;
const lng = pos.coords.longitude;

// first time marker
if (!userMarker) {
userMarker = L.circleMarker([lat, lng], {
radius: 8,
color: "#3b82f6",
fillColor: "#3b82f6",
fillOpacity: 0.8
}).addTo(map);
} else {
userMarker.setLatLng([lat, lng]);
}

// follow mode
if (followUser) {
map.setView([lat, lng], 15);
}

document.getElementById("panel").innerHTML = `
<div class="card">
<h2>📍 GPS Active</h2>
<p>Lat: ${lat.toFixed(5)}</p>
<p>Lng: ${lng.toFixed(5)}</p>

<button onclick="stopGPS()">Stop GPS</button>
<button class="smallBtn" onclick="toggleFollow()">Toggle Follow</button>
</div>
`;

},
err => {
alert("GPS permission denied or unavailable");
},
{
enableHighAccuracy: true,
maximumAge: 10000,
timeout: 10000
}
);

}

// ===============================
// STOP GPS
// ===============================
function stopGPS() {
if (watchId) navigator.geolocation.clearWatch(watchId);
watchId = null;
}

// ===============================
// TOGGLE FOLLOW MODE
// ===============================
function toggleFollow() {
followUser = !followUser;
}

// ===============================
// OPTIONAL TRAIL MARKERS (MINIMAL)
// ===============================
trails.forEach(t => {
L.marker([t.lat, t.lng])
.addTo(map)
.bindPopup(t.name);
});

</script>

</body>
</html>
