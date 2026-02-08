# Concept Graph Visualization

Interactive force-directed graph using p5.js.

## Usage

Open `index.html` in a browser or serve locally:
```bash
python3 -m http.server 8080
# Then open http://localhost:8080
```

## Customization

Edit `nodesData` and `linksData` arrays to use your own data:

```javascript
const nodesData = [
  { id: 'unique-id', label: 'Display Name', group: 'category' }
];

const linksData = [
  { source: 'id-1', target: 'id-2' }
];
```

## Groups

| Group | Color |
|-------|-------|
| tool | Blue |
| creative | Red |
| infra | Green |
| system | Orange |
