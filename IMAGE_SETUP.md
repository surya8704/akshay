# Image Setup Guide for Akshay Industries Website

## Folder Structure
Create an `images` folder in `/c:/Users/shiva/Desktop/Akshay/` with the following files:

```
images/
├── transformer-power.jpg         (Power Transformer Tank)
├── transformer-distribution.jpg  (Distribution Transformer Tank)
├── crgo-cores.jpg               (CRGO Lamination Cores/Assembly)
└── transformer-assembly.jpg     (Transformer Assembly/Factory)
```

## Image Placement in Website

### 1. **About Section Gallery** (Main feature)
   - Rotates through 3 images with navigation
   - **Images used:**
     - `transformer-power.jpg` (first/default)
     - `transformer-distribution.jpg` (second)
     - `crgo-cores.jpg` (third)

### 2. **Navigation Bar** (top-left)
   - Logo: `logo.png`
   - Size: 40x40px

### 3. **Footer** (bottom)
   - Logo: `logo.png`
   - Size: 50x50px

## Image Requirements

| Image | Dimensions | Size | Format | Purpose |
|-------|-----------|------|--------|---------|
| transformer-power.jpg | 1200x900px | <2MB | JPG | Power transformer showcase |
| transformer-distribution.jpg | 1200x900px | <2MB | JPG | Distribution transformer |
| crgo-cores.jpg | 1200x900px | <2MB | JPG | CRGO lamination cores |
| transformer-assembly.jpg | 1200x900px | <2MB | JPG | Factory/assembly (optional) |
| logo.png | 200x200px | <500KB | PNG | Company logo |

## Gallery Controls

The About section includes:
- **Auto-rotation:** Images cycle through smoothly
- **Manual controls:** ◀ ▶ buttons to navigate
- **Captions:** Descriptive text overlay at bottom
- **Smooth transitions:** 0.8s fade effect between images

## Optimization Tips

1. **Compress images** before uploading:
   - Use TinyPNG or similar tool
   - Keep under 2MB each

2. **Use appropriate formats:**
   - JPG for photographs (transformers, factory)
   - PNG for logos (transparent background)

3. **Maintain aspect ratio:**
   - Recommended: 4:3 (1200x900) for gallery images

## Testing

After placing images:
1. Open `index.html` in browser
2. Navigate to "About" section
3. Verify gallery displays correctly
4. Test ◀ ▶ navigation buttons
5. Check responsive layout on mobile

## Fallback Display

If images fail to load, placeholder SVG graphics will display automatically with:
- Gray background
- Centered text label
- Professional appearance

This ensures site functionality even if images are missing.
