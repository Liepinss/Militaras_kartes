# Kartes — 1. posms

## Palaišana
    npm install
    # kartes fails (vienreiz), skat. zemāk
    npm run dev

## Latvijas kartes fails
    brew install pmtiles
    # Atver https://maps.protomaps.com/builds/ un nokopē jaunākā build .pmtiles URL
    pmtiles extract <BUILD_URL> public/maps/latvia.pmtiles --bbox=20.9,55.6,28.3,58.1 --maxzoom=12

Sāc ar --maxzoom=12 (mazs fails). Vēlāk var palielināt uz 14-15.
