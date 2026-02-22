# Berries Pokédex

A beautiful, interactive web application that displays Pokémon berries with their firmness levels and flavors. Built with React.js and Framer Motion for smooth, playful animations.
## Features

- **Interactive Firmness Slider** - Visually appealing slider with smooth animations to filter berries by firmness level
- **Real-time Search** - Search berries by name with a 1-second debounce mechanism
- **Animated UI** - Smooth transitions and micro-interactions powered by Framer Motion
- **Responsive Design** - Fully optimized for both desktop and mobile devices
- **API Integration** - Fetches real data from the PokéAPI
- **Flavor Tags** - Color-coded flavor chips showing berry characteristics


## Technologies Used

- **React.js** (18+) - UI library
- **Framer Motion** - Animation library
- **PokéAPI** - Data source for berries
- **CSS-in-JS** - Inline styling for component-based architecture

## Run the project locally

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Required packages**
   ```bash
   npm install react framer-motion
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173/`


## Project Structure

```bash

src/
├── App.jsx                                 # Main application component
│   ├── components/
│   │   ├── BerriesCollection.jsx           # Container for search and berries
│   │   ├── BerriesList.jsx                 # List container component
│   │   ├── BerryCard.jsx                   # Individual berry card
│   │   ├── FirmnessLevel.jsx               # Individual firmness button
│   │   ├── FirmnessSlider.jsx              # Desktop vertical slider
│   │   ├── FlavorChip.jsx                  # Flavor badge component
│   │   ├── LoadingSpinner.jsx              # Loading state component
│   │   ├── MobileFirmnessSelector.jsx      # Mobile horizontal selector
│   │   ├── SearchBar.jsx                   # Search input component
│   ├── hooks/                              # Custom hooks for logic reusability
│   │   ├── useBerries()
│   │   ├── useDebounce()                   # Custom hook for search debouncing
│   │   ├── useFilteredBerries()            # Custom hook to filter berries
│   │   ├── useFirmnessGradient()           # Custom hook fro firmness gradient
│   │   ├── useFirmnessSlider()             # Custom hook fro firmness slider
│   │   ├── useGetCounts()                  # Custom hook for getting counts
│   │   ├── useSliderPosition()             # Custom hook to slider position
│   │   └── useWindowSize()                 # Custom hook for responsive design
│   ├── layouts/
│   │   └── BerryPokedex.tsx                # Main layout wrapper
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   ├── main.tsx
│   └── index.html

```

## API Integration

The app fetches data from the PokéAPI

### Data Processing

- Fetches all berries (limit: 64)
- Filters flavors with potency > 0
- Categorizes by firmness level
- Processes berry names and properties

## Responsive Design

### Desktop (≥768px)
- Vertical firmness slider on the left
- Berry list on the right
- Full-sized cards and chips

### Mobile (<768px)
- Horizontal scrollable firmness selector
- Stacked layout
- Optimized touch targets
- Reduced font sizes and padding

## Animations

- **Slider Movement** - Spring animation
- **Card Entrance** - Staggered fade-in with delays
- **Hover Effects** - Scale transformations
- **Icon Rotation** - 360° rotation on hover
- **Chip Pop-in** - Scale animation from 0 to 1


## ⚡ Performance Optimizations

- **Debounced Search** - Reduces filtering operations
- **AnimatePresence** - Smooth enter/exit animations
- **Efficient Filtering** - Single pass through berry array
- **Lazy Calculations** - Counts computed only when needed

## Known Limitations

- Requires internet connection for API access
- Limited to 64 berries (API limit in current implementation)
- Browser storage APIs (localStorage/sessionStorage) not used


## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- [PokéAPI](https://pokeapi.co/) - For providing the berry data
- Raspberry Pi Logo - Used as berry icon placeholder

## Contact

For questions or feedback, please open an issue on GitHub.

---

# Author - Daniel Ehrlich


***Made with ❤️ for Mesh Security Home Assignment***# berries-pokedex-app
