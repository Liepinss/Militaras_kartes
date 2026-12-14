<script setup>
import { ref, onMounted } from 'vue'
import maplibregl from 'maplibre-gl'
import { Protocol } from 'pmtiles'
import { layers, namedFlavor } from '@protomaps/basemaps'
import {
  TerraDraw, TerraDrawPointMode, TerraDrawLineStringMode,
  TerraDrawPolygonMode, TerraDrawSelectMode,
} from 'terra-draw'
import { TerraDrawMapLibreGLAdapter } from 'terra-draw-maplibre-gl-adapter'
import length from '@turf/length'
import area from '@turf/area'
import { forward as toMgrs, toPoint as fromMgrs } from 'mgrs'

const STORE_KEY = 'kartes-iezimejumi'
const TERRAIN_TILE_SIZE = 512 // ja ēnojums izskatās nobīdīts, nomaini uz 256
const IMPORTANT_VISIBLE_MAX_ZOOM = 18

const regions = [
  { id: 'latvia',     label: 'Latvija',       bbox: [20.9, 55.6, 28.3, 58.1] },
  { id: 'denmark',    label: 'Dānija',        bbox: [7.9, 54.5, 15.3, 57.8] },
  { id: 'germany',    label: 'Vācija',        bbox: [5.8, 47.2, 15.1, 55.1] },
  { id: 'sweden',     label: 'Zviedrija',     bbox: [10.9, 55.3, 24.2, 69.1] },
  { id: 'baltic-sea', label: 'Baltijas jūra', bbox: [9.0, 53.5, 30.4, 66.0] },
]
const region = ref('latvia')
const mapUrl = (id) => `pmtiles://${location.origin}/maps/${id}.pmtiles`

const modes = [
  { id: 'static', label: 'Skatīt' },
  { id: 'point', label: 'Piespraude' },
  { id: 'linestring', label: 'Līnija' },
  { id: 'polygon', label: 'Apgabals' },
  { id: 'select', label: 'Rediģēt' },
]

const mapEl = ref(null)
const mode = ref('static')
const status = ref('')
const info = ref('')
const cursor = ref('')
const coordFormat = ref('dd')
const query = ref('')
const hillshade = ref(false)
const bathymetry = ref(false)
const showMedical = ref(false)
const color = ref('#e11d48')
const width = ref(4)
const dashed = ref(false)
const pointName = ref('')
const pointDescription = ref('')
const pointImageUrl = ref('')
const pointPreviewUrl = ref('')
const showImportantPoints = ref(true)
const elapsedHours = ref(0)
const advanceMarker = ref(null)
let map, draw, marker
let importantMarkers = []
let lastCursor = null

const importantPoints = [
  { name: 'Rīgas lidosta', lng: 23.971, lat: 56.923, description: 'Svarīgs civilās aviācijas un transporta punkts' },
  { name: 'Rīgas osta', lng: 24.105, lat: 56.967, description: 'Jūras vārti un kravu loģistikas punkts' },
  { name: 'Liepājas osta', lng: 21.017, lat: 56.519, description: 'Svarīgs piekrastes loģistikas punkts' },
  { name: 'Ventspils osta', lng: 21.558, lat: 57.394, description: 'Jūras vārti un enerģētikas loģistikas punkts' },
  { name: 'Daugavpils', lng: 26.535, lat: 55.871, description: 'Austrumu Latgales loģistikas un pārvietošanās punkts' },
]

// ---------- stils (katram objektam savs, saglabājas īpašībās) ----------
const colorOf = (f) => f.properties.color ?? color.value
const widthOf = (f) => f.properties.width ?? width.value
const dashOf = (f) => ((f.properties.dash ?? dashed.value) ? [8, 6] : undefined)

// ---------- koordinātas ----------
function dms(v, pos, neg) {
  const h = v >= 0 ? pos : neg
  v = Math.abs(v)
  const d = Math.floor(v)
  const m = Math.floor((v - d) * 60)
  const s = ((v - d) * 60 - m) * 60
  return `${d}°${String(m).padStart(2, '0')}′${s.toFixed(1).padStart(4, '0')}″${h}`
}
function formatCoord({ lng, lat }) {
  try {
    if (coordFormat.value === 'mgrs') return toMgrs([lng, lat], 5)
    if (coordFormat.value === 'dms') return `${dms(lat, 'N', 'S')} ${dms(lng, 'E', 'W')}`
  } catch { return '—' }
  return `${lat.toFixed(5)}, ${lng.toFixed(5)}`
}
function refreshCursor() {
  if (lastCursor) cursor.value = formatCoord(lastCursor)
}

function goTo() {
  const q = query.value.trim()
  if (!q) return
  let ll
  if (/^[\s\d.,;+-]+$/.test(q)) {
    const n = q.match(/-?\d+(?:\.\d+)?/g)
    if (n && n.length >= 2) ll = [Number(n[1]), Number(n[0])] // ievade: platums, garums
  } else {
    try { ll = fromMgrs(q.replace(/\s+/g, '').toUpperCase()) } catch { /* nederīgs */ }
  }
  if (!ll || Math.abs(ll[1]) > 90 || Math.abs(ll[0]) > 180 || ll.some(Number.isNaN)) {
    status.value = 'Neatpazītas koordinātas (piem. 56.95, 24.10 vai 35VMF1234567890)'
    return
  }
  status.value = ''
  marker?.remove()
  marker = new maplibregl.Marker({ color: '#111' }).setLngLat(ll).addTo(map)
  map.flyTo({ center: ll, zoom: Math.max(map.getZoom(), 11) })
}

// ---------- mērījumi ----------
const fmtLen = (km) => (km < 1 ? `${(km * 1000).toFixed(0)} m` : `${km.toFixed(2)} km`)
const fmtArea = (m2) =>
  m2 < 1e4 ? `${m2.toFixed(0)} m²` : m2 < 1e6 ? `${(m2 / 1e4).toFixed(2)} ha` : `${(m2 / 1e6).toFixed(2)} km²`

function showInfo(id) {
  const f = draw.getSnapshot().find((x) => x.id === id)
  if (!f) { info.value = ''; pointPreviewUrl.value = ''; return }
  pointPreviewUrl.value = f.properties.imageUrl || ''
  const g = f.geometry
  const line = (coords) => length({ type: 'Feature', properties: {}, geometry: { type: 'LineString', coordinates: coords } }, { units: 'kilometers' })
  if (g.type === 'LineString') {
    const segments = g.coordinates.slice(1).map((coord, i) =>
      `Posms ${i + 1}: ${fmtLen(line([g.coordinates[i], coord]))}`)
    const tripHours = line(g.coordinates) / 5
    info.value = [...segments, `Kopā: ${fmtLen(line(g.coordinates))}`, `Paredzamais laiks ar 5 km/h: ${fmtHours(tripHours)}`].join('\n')
  }
  else if (g.type === 'Polygon') info.value = `Laukums: ${fmtArea(area(f))} · Perimetrs: ${fmtLen(line(g.coordinates[0]))}`
  else {
    const p = f.properties
    pointPreviewUrl.value = p.imageUrl || ''
    const details = [
      p.name ? `Nosaukums: ${p.name}` : '',
      p.description ? `Apraksts: ${p.description}` : '',
      `Punkts: ${formatCoord({ lng: g.coordinates[0], lat: g.coordinates[1] })}`,
      p.imageUrl ? `Attēls: ${p.imageUrl}` : '',
    ].filter(Boolean)
    info.value = details.join('\n')
  }
}

const fmtHours = (hours) => {
  if (hours < 1) return `${Math.round(hours * 60)} min`
  const whole = Math.floor(hours)
  const minutes = Math.round((hours - whole) * 60)
  return `${whole} h${minutes ? ` ${minutes} min` : ''}`
}

// ---------- darbības ----------
const GUIDE_KEYS = ['selectionPoint', 'midPoint', 'closingPoint', 'snappingPoint', 'coordinatePoint', 'currentlyDrawing', 'edited']
function save() {
  const real = draw.getSnapshot()
    .filter((f) => !GUIDE_KEYS.some((k) => f.properties[k]))
    .map((f) => ({ ...f, properties: { ...f.properties, selected: undefined } }))
  localStorage.setItem(STORE_KEY, JSON.stringify(real))
}
const selectedIds = () => draw.getSnapshot().filter((f) => f.properties.selected).map((f) => f.id)

function setMode(m) { mode.value = m; draw.setMode(m) }
function removeSelected() {
  const ids = selectedIds()
  if (ids.length) { draw.removeFeatures(ids); info.value = ''; save() }
}
function clearAll() {
  if (confirm('Dzēst visus iezīmējumus?')) { draw.clear(); info.value = ''; save() }
}
function applyStyle() {
  selectedIds().forEach((id) =>
    draw.updateFeatureProperties(id, { color: color.value, width: width.value, dash: dashed.value }))
  save()
}
function applyPointDetails() {
  selectedIds().forEach((id) => {
    const f = draw.getSnapshot().find((x) => x.id === id)
    if (f?.geometry.type === 'Point') {
      draw.updateFeatureProperties(id, {
        name: pointName.value.trim(),
        description: pointDescription.value.trim(),
        imageUrl: pointImageUrl.value.trim(),
      })
    }
  })
  if (selectedIds().length) showInfo(selectedIds()[0])
  save()
}
function createRoute() {
  const points = draw.getSnapshot()
    .filter((f) => f.geometry.type === 'Point' && !f.properties.selectionPoint)
  if (points.length < 2) {
    status.value = 'Maršruta izveidei nepieciešami vismaz 2 punkti'
    return
  }
  const coordinates = points.map((f) => f.geometry.coordinates)
  draw.addFeatures([{
    type: 'Feature',
    properties: { color: '#2563eb', width: 5, dash: false, route: true },
    geometry: { type: 'LineString', coordinates },
  }])
  status.value = `Izveidots vienkāršots maršruts caur ${points.length} punktiem`
  save()
  const route = draw.getSnapshot().find((f) => f.properties.route)
  if (route) showInfo(route.id)
}
function updateAdvance() {
  if (!draw) return
  const route = draw.getSnapshot().find((f) =>
    f.geometry.type === 'LineString' && f.properties.route)
  if (!route) { advanceMarker?.remove(); advanceMarker = null; return }

  const coords = route.geometry.coordinates
  const segments = coords.slice(1).map((coord, i) =>
    lineLength([coords[i], coord]))
  const total = segments.reduce((sum, value) => sum + value, 0)
  const target = total * (elapsedHours.value / 24)
  let traveled = 0
  let position = coords[0]

  for (let i = 0; i < segments.length; i++) {
    if (target <= traveled + segments[i]) {
      const ratio = segments[i] ? (target - traveled) / segments[i] : 0
      position = [
        coords[i][0] + (coords[i + 1][0] - coords[i][0]) * ratio,
        coords[i][1] + (coords[i + 1][1] - coords[i][1]) * ratio,
      ]
      break
    }
    traveled += segments[i]
    position = coords[i + 1]
  }

  advanceMarker?.remove()
  advanceMarker = new maplibregl.Marker({ color: '#111827' }).setLngLat(position).addTo(map)
  status.value = `Virzības modelis: ${elapsedHours.value} h, aptuveni ${fmtLen((total * elapsedHours.value / 24))}`
}
function lineLength(coords) {
  return length({
    type: 'Feature',
    properties: {},
    geometry: { type: 'LineString', coordinates: coords },
  }, { units: 'kilometers' })
}
function setRegion(id) {
  region.value = id
  const r = regions.find((r) => r.id === id)
  map.getSource('protomaps').setUrl(mapUrl(id))
  map.fitBounds([[r.bbox[0], r.bbox[1]], [r.bbox[2], r.bbox[3]]], { padding: 20 })
}
function toggleHillshade() {
  if (!map.getSource('terrain')) {
    map.addSource('terrain', {
      type: 'raster-dem',
      url: `pmtiles://${location.origin}/maps/terrain.pmtiles`,
      tileSize: TERRAIN_TILE_SIZE,
      encoding: 'terrarium',
    })
    const before = map.getStyle().layers.find((l) => l.type === 'line')?.id
    map.addLayer({
      id: 'hillshade', type: 'hillshade', source: 'terrain',
      paint: { 'hillshade-exaggeration': 0.5, 'hillshade-shadow-color': '#3a3a3a' },
    }, before)
  }
  map.setLayoutProperty('hillshade', 'visibility', hillshade.value ? 'visible' : 'none')
}
function toggleBathymetry() {
  if (!map.getSource('emodnet-bathymetry')) {
    map.addSource('emodnet-bathymetry', {
      type: 'raster',
      tiles: [
        'https://ows.emodnet-bathymetry.eu/wms?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&BBOX={bbox-epsg-3857}&FORMAT=image/png&TRANSPARENT=true&WIDTH=256&HEIGHT=256&CRS=EPSG:3857&LAYERS=emodnet:mean&STYLES=multicolour',
      ],
      tileSize: 256,
      attribution: '© EMODnet Bathymetry',
    })
    map.addLayer({
      id: 'emodnet-bathymetry',
      type: 'raster',
      source: 'emodnet-bathymetry',
      paint: { 'raster-opacity': 0.75 },
    })
  }
  map.setLayoutProperty(
    'emodnet-bathymetry',
    'visibility',
    bathymetry.value ? 'visible' : 'none',
  )
}
function renderImportantPoints() {
  importantMarkers.forEach((item) => item.remove())
  importantMarkers = []
  if (!showImportantPoints.value) return
  importantPoints.forEach((point) => {
    const popup = new maplibregl.Popup({ offset: 18 }).setHTML(
      `<b>${point.name}</b><br>${point.description}`
    )
    const item = new maplibregl.Marker({ color: '#d97706' })
      .setLngLat([point.lng, point.lat])
      .setPopup(popup)
      .addTo(map)
    importantMarkers.push(item)
  })
}
function toggleImportantPoints() {
  renderImportantPoints()
}
function exportGeoJSON() {
  const data = { type: 'FeatureCollection', features: JSON.parse(localStorage.getItem(STORE_KEY) || '[]') }
  const blob = new Blob([JSON.stringify(data)], { type: 'application/geo+json' })
  const a = document.createElement('a')
  a.href = URL.createObjectURL(blob)
  a.download = 'iezimejumi.geojson'
  a.click()
}
async function importGeoJSON(e) {
  const file = e.target.files[0]
  if (!file) return
  try {
    const data = JSON.parse(await file.text())
    draw.addFeatures(data.features)
    save()
    status.value = `Importēti ${data.features.length} objekti`
  } catch (err) {
    status.value = 'Importa kļūda: ' + err.message
  }
  e.target.value = ''
}
function importPointImage(e) {
  const file = e.target.files[0]
  if (!file) return
  if (file.size > 2 * 1024 * 1024) {
    status.value = 'Attēls ir pārāk liels (maksimums 2 MB)'
    e.target.value = ''
    return
  }
  const reader = new FileReader()
  reader.onload = () => {
    pointImageUrl.value = String(reader.result)
    pointPreviewUrl.value = String(reader.result)
    applyPointDetails()
  }
  reader.readAsDataURL(file)
  e.target.value = ''
}

onMounted(() => {
  maplibregl.addProtocol('pmtiles', new Protocol().tile)

  map = new maplibregl.Map({
    container: mapEl.value,
    center: [24.6, 56.9],
    zoom: 7,
    maxZoom: IMPORTANT_VISIBLE_MAX_ZOOM,
    minZoom: 2,
    style: {
      version: 8,
      glyphs: `${location.origin}/fonts/{fontstack}/{range}.pbf`,
      sources: { protomaps: { type: 'vector', url: mapUrl('latvia'), attribution: '© OpenStreetMap' } },
      layers: layers('protomaps', namedFlavor('light'), { lang: 'en' }),
    },
  })
  map.addControl(new maplibregl.NavigationControl(), 'top-right')
  map.addControl(new maplibregl.ScaleControl({ unit: 'metric' }), 'bottom-right')
  map.addControl(new maplibregl.GeolocateControl({ trackUserLocation: true }), 'top-right')
  map.on('mousemove', (e) => { lastCursor = e.lngLat; refreshCursor() })

  map.on('load', () => {
    renderImportantPoints()
    const editable = { feature: { draggable: true, coordinates: { midpoints: true, draggable: true, deletable: true } } }
    draw = new TerraDraw({
      adapter: new TerraDrawMapLibreGLAdapter({ map, lib: maplibregl }),
      modes: [
        new TerraDrawPointMode({ styles: { pointColor: colorOf, pointWidth: (f) => widthOf(f) + 4 } }),
        new TerraDrawLineStringMode({
          styles: { lineStringColor: colorOf, lineStringWidth: widthOf, lineStringDash: dashOf },
        }),
        new TerraDrawPolygonMode({
          styles: { fillColor: colorOf, outlineColor: colorOf, outlineWidth: widthOf, fillOpacity: 0.25 },
        }),
        new TerraDrawSelectMode({
          flags: { point: { feature: { draggable: true } }, linestring: editable, polygon: editable },
        }),
      ],
    })
    draw.start()

    const saved = localStorage.getItem(STORE_KEY)
    if (saved) { try { draw.addFeatures(JSON.parse(saved)) } catch { /* ignorē */ } }

    draw.on('finish', (id, ctx) => {
      if (ctx?.action === 'draw') {
        draw.updateFeatureProperties(id, { color: color.value, width: width.value, dash: dashed.value })
      }
      showInfo(id)
      save()
    })
    draw.on('select', (id) => {
      const f = draw.getSnapshot().find((x) => x.id === id)
      if (f?.properties.color) { color.value = f.properties.color; width.value = f.properties.width ?? width.value; dashed.value = !!f.properties.dash }
      if (f?.geometry.type === 'Point') {
        pointName.value = f.properties.name ?? ''
        pointDescription.value = f.properties.description ?? ''
        pointImageUrl.value = f.properties.imageUrl ?? ''
      }
      showInfo(id)
    })
    draw.on('deselect', () => {
      info.value = ''
      pointPreviewUrl.value = ''
      pointName.value = ''
      pointDescription.value = ''
      pointImageUrl.value = ''
    })
  })
})
</script>

<template>
  <div id="map" ref="mapEl"></div>
  <div class="ui">
    <details class="tools-menu">
      <summary>Kartes rīki <span class="current-mode">{{ modes.find((m) => m.id === mode)?.label }}</span></summary>
      <div class="tools-content">
        <section class="tool-group">
          <h2>Kartes skats</h2>
          <div class="row">
            <label>Reģions
              <select :value="region" @change="setRegion($event.target.value)">
                <option v-for="r in regions" :key="r.id" :value="r.id">{{ r.label }}</option>
              </select>
            </label>
            <label><input type="checkbox" v-model="hillshade" @change="toggleHillshade" /> Reljefs</label>
            <label><input type="checkbox" v-model="bathymetry" @change="toggleBathymetry" /> Jūras dziļumi</label>
            <label><input type="checkbox" v-model="showImportantPoints" @change="toggleImportantPoints" /> Svarīgi punkti LV</label>
          </div>
          <div class="row">
            <select v-model="coordFormat" aria-label="Koordinātu formāts" @change="refreshCursor">
              <option value="dd">Grādi (DD)</option><option value="dms">Grādi/min/sek</option><option value="mgrs">MGRS</option>
            </select>
            <input class="search" v-model="query" placeholder="Koordinātas vai MGRS" @keyup.enter="goTo" />
            <button @click="goTo">Iet uz</button>
          </div>
        </section>
        <section class="tool-group">
          <h2>Uzzīmēt un rediģēt</h2>
          <div class="row">
            <button v-for="m in modes" :key="m.id" :class="{ active: mode === m.id }" @click="setMode(m.id)">{{ m.label }}</button>
            <button @click="removeSelected">Dzēst iezīmēto</button>
            <button @click="clearAll">Notīrīt visu</button>
          </div>
          <div class="row">
            <label>Krāsa <input type="color" v-model="color" @input="applyStyle" /></label>
            <label>Līnijas biezums
              <select v-model.number="width" @change="applyStyle">
                <option :value="2">Plāna</option><option :value="4">Vidēja</option><option :value="7">Bieza</option>
              </select>
            </label>
            <label><input type="checkbox" v-model="dashed" @change="applyStyle" /> Raustīta</label>
          </div>
        </section>
        <section class="tool-group">
          <h2>Punkti un maršruti</h2>
          <div class="row">
            <input v-model="pointName" placeholder="Punkta nosaukums" @change="applyPointDetails" />
            <input v-model="pointDescription" placeholder="Punkta apraksts" @change="applyPointDetails" />
            <input v-model="pointImageUrl" placeholder="Attēla URL" @change="applyPointDetails" />
            <label>Attēls<input type="file" accept="image/*" hidden @change="importPointImage" /></label>
          </div>
          <div class="row">
            <button @click="createRoute">Maršruts caur punktiem</button>
            <label>Virzības laiks: {{ elapsedHours }} h
              <input type="range" min="0" max="24" step="1" v-model.number="elapsedHours" @input="updateAdvance" />
            </label>
          </div>
        </section>
        <section class="tool-group">
          <h2>Dati un palīgs</h2>
          <div class="row">
            <button @click="exportGeoJSON">Eksportēt</button>
            <label>Importēt<input type="file" accept=".geojson,.json" hidden @change="importGeoJSON" /></label>
            <button :class="{ active: showMedical }" @click="showMedical = !showMedical">Medicīnas informācija</button>
          </div>
        </section>
        <aside v-if="showMedical" class="medical-panel">
          <div class="medical-header">
            <h2>Medicīnas atbalsta līmeņi</h2>
            <button @click="showMedical = false">Aizvērt</button>
          </div>
          <p class="medical-note">
            Izglītojošs pārskats. Role 0 ir neformāls termins: pašpalīdzība un biedra palīdzība traumas vietā.
            Lai veiktu reālu aprūpi, jāizmanto apmācīts personāls un spēkā esošas valsts/organizācijas instrukcijas.
          </p>
          <img src="/medical/roles.png" alt="NATO medicīnas atbalsta līmeņu Role 0 līdz Role 4 ilustrācija" />
          <img src="/medical/march.png" alt="TCCC MARCH pirmās aprūpes secības ilustrācija" />
          <div class="medical-list">
            <b>Role 1:</b> vienības līmenī šķirošana, dzīvības zīmju stabilizācija un evakuācijas sagatavošana.<br />
            <b>Role 2:</b> izvirzīta medicīniskā aprūpe ar ierobežotu ķirurģisku un intensīvo aprūpi.<br />
            <b>Role 3:</b> lauka hospitālis ar plašāku operāciju, resursu un intensīvās terapijas nodrošinājumu.<br />
            <b>Role 4:</b> pilna ārstēšana mājas valstī, speciālā aprūpe un reabilitācija.
          </div>
          <div class="medical-sources">
            <b>Avoti:</b>
            <a href="https://www.nato.int/en/what-we-do/operations-and-missions/military-medical-support" target="_blank" rel="noopener">NATO militārās medicīniskās atbalsta lapa</a>
            <a href="https://www.deployedmedicine.com/" target="_blank" rel="noopener">DoD Deployed Medicine / Joint Trauma System</a>
            <a href="https://jts.health.mil/index.cfm/PI_CPGs/cpgs" target="_blank" rel="noopener">Joint Trauma System — Clinical Practice Guidelines</a>
            <small>AJP-4.10 pilnais publicētais teksts šajā vietnē NAV piesaistīts; konkrētus NATO skaitļus pirms operatīvas lietošanas jāpārbauda organizācijas apstiprinātajā dokumentācijā.</small>
          </div>
        </aside>
      </div>
    </details>
  </div>
  <div class="bottom">
    <div v-if="info"><b>{{ info }}</b></div>
    <div v-if="pointPreviewUrl" class="point-preview">
      <img :src="pointPreviewUrl" alt="Punkta attēls" />
    </div>
    <div v-if="status">{{ status }}</div>
    <div class="mono">{{ cursor }}</div>
  </div>
</template>