# Boston School Location Analysis - Interactive Demo

This interactive map visualizes Boston-area schools and census tracts with dynamic enrollment score calculations based on tuition levels.

## Files Included

- `index.html` - Main interactive map application
- `boston_enrollment_tracts.geojson` - Census tract geometry data with enrollment scores
- `serve.py` - Local HTTP server for testing (avoids CORS issues)
- `README.md` - This file

## Features

- **Interactive Map**: Click census tracts to see detailed school contribution breakdowns
- **Dynamic Tuition Analysis**: Change tuition levels to see how enrollment scores change
- **School Markers**: Sized by enrollment, colored by tuition level
- **Absolute Color Scale**: Consistent coloring across tuition levels (2500+ = yellow threshold)
- **Real-time Calculations**: Enrollment scores calculated on-the-fly using distance and tuition scaling

## Local Testing

### Option 1: Python HTTP Server (Recommended)
```bash
python serve.py
```
Then open: http://localhost:8000

### Option 2: Manual Python Server
```bash
python -m http.server 8000
```
Then open: http://localhost:8000

## GitHub Pages Deployment

1. Create a new GitHub repository
2. Upload all files to the repository
3. Go to Settings > Pages
4. Set source to "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Your demo will be available at: `https://yourusername.github.io/repositoryname`

## Model Details

**Enrollment Score Calculation:**
- Distance scaling: 1.0 within 5 miles, linear decay to 0 at 20 miles
- Tuition scaling: 1.0 if school tuition ≥ selected tuition, linear decay to 0 at 25% of selected tuition
- Formula: `Σ(enrollment × distance_factor × tuition_factor)` for all schools within 20 miles

**Color Scale:**
- Red (5000+): Excellent enrollment potential
- Orange (3000-4999): Very good potential
- Yellow (2500-2999): Good potential (key threshold)
- Light Green (1500-2499): Fair potential
- Green (500-1499): Moderate potential
- Light Blue (0-499): Low potential

## Usage Instructions

1. **Select Tuition Level**: Use dropdown to change proposed tuition
2. **Explore Tracts**: Click any census tract to see school contributions
3. **Analyze Schools**: School markers show tuition (color) and enrollment (size)
4. **Compare Scenarios**: Change tuition levels to see which areas remain viable

Perfect for strategic planning and market analysis!
