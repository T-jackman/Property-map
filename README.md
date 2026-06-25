# GLO Properties Map - 1,000+ Acre Tracts

Interactive map visualization of General Land Office properties with 1,000+ acre tracts across Texas.

## 🌐 Live Site

Your website is now live and automatically updates!

**Visit:** https://t-jackman.github.io/Property-map/

## 🚀 How It Works

### Automatic Updates
- Push changes to this repository
- GitHub Actions automatically deploys to GitHub Pages
- Your site updates within seconds

### To Update the Map
1. Edit `property-map (4).html` in the repository
2. Commit and push your changes
3. The site automatically rebuilds and deploys

### To Update Property Data
Modify the `PROPERTIES` array in the HTML file with new property data in this format:
```javascript
{
  "owner": "Owner Name",
  "acres": 1000.00,
  "lat": 33.35435,
  "lng": -96.52746,
  "address": "Address",
  "county": "County",
  "state": "Texas",
  "geom": { /* GeoJSON geometry */ },
  "sim": false,
  "conf": "holding",
  "match_ac": 1392.2,
  "match_owner": "OWNER NAME"
}
```

## 📊 Features

- **Interactive Map**: Click properties to see details
- **Search Functionality**: Find properties by name
- **County Filter**: Filter by Texas county
- **Real-time Statistics**: View total acres and property count
- **Responsive Design**: Works on desktop and mobile
- **Property Details**: Popup with owner, acres, address, and county

## 🔧 Customization

Edit the CSS variables in the `<style>` section to customize colors:
- `--ink`: Dark background
- `--paper`: Light text
- `--blaze`: Orange accent
- `--bound`: Green highlight

## 📝 Share Your Map

Share this link with anyone:
```
https://t-jackman.github.io/Property-map/
```

No installation or setup needed - it works in any web browser!

## 🛠️ Technical Stack

- **Leaflet.js**: Interactive maps
- **HTML5**: Structure
- **CSS3**: Styling
- **JavaScript**: Interactivity
- **GitHub Pages**: Hosting & Auto-deployment

## 📄 License

All property data is sourced from General Land Office (GLO) records.
