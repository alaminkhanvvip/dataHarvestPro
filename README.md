# DataHarvest Pro

Comprehensive user intelligence and behavioral analytics platform with advanced data collection capabilities.

## Overview

DataHarvest Pro is a sophisticated user profiling system that demonstrates comprehensive data collection techniques through OAuth authentication. It showcases advanced browser fingerprinting, behavioral analysis, and predictive profiling capabilities.

## Key Features

### Authentication & Data Collection
- **Multi-Provider OAuth**: Google and GitHub with extensive scope permissions
- **Extended API Integration**: Fetches comprehensive user data from provider APIs
- **Real-time Monitoring**: Continuous performance, network, and battery tracking
- **Behavioral Analytics**: Mouse patterns, keystroke dynamics, scroll behavior

### Advanced Fingerprinting
- **Device Fingerprinting**: Hardware specs, browser capabilities, installed fonts
- **Network Analysis**: Connection type, ISP detection, VPN identification
- **Biometric Data**: Camera/microphone access, touch pressure patterns
- **Sensor Integration**: Accelerometer, gyroscope, ambient light sensors

### Intelligence & Profiling
- **Economic Profiling**: Income estimation, spending behavior analysis
- **Health Metrics**: Sleep patterns, stress indicators, fitness interests
- **Psychological Profiling**: Personality traits, emotional state analysis
- **Risk Assessment**: Financial, privacy, and security risk evaluation
- **Predictive Analytics**: Purchase predictions, health trends, risk factors

### Data Sources
- Firebase user authentication data
- Google APIs (Gmail, Drive, Calendar, YouTube, Photos)
- GitHub APIs (repos, organizations, activity)
- Browser APIs (WebGL, Canvas, Audio, Battery)
- Geolocation and IP-based location services
- Real-time performance and network monitoring

## Installation

```bash
git clone https://github.com/alaminkhanvvip/dataharvest-pro.git
cd dataharvest-pro
npm install
npm run dev
```

## Environment Setup

Create `.env` file with Firebase configuration:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

## Tech Stack

- **Frontend**: React 19, Vite
- **Authentication**: Firebase Auth
- **Storage**: LocalForage for client-side data persistence
- **APIs**: Google APIs, GitHub API, IP geolocation services
- **Routing**: React Router DOM
- **Styling**: CSS modules with responsive design

## Project Structure

```
src/
├── components/          # UI components
│   ├── AuthButtons.jsx  # OAuth authentication buttons
│   ├── UserProfile.jsx  # Comprehensive user data display
│   ├── DataExporter.jsx # Data export functionality
│   └── Toast.jsx        # Notification system
├── fairbase/           # Firebase configuration
├── hooks/              # Custom React hooks
│   └── useAuth.js      # Authentication hook with OAuth scopes
├── utils/              # Core functionality
│   ├── analytics.js    # Behavioral tracking and fingerprinting
│   ├── apiClient.js    # External API integrations
│   ├── realtime.js     # Real-time monitoring system
│   └── storage.js      # Client-side data persistence
└── App.jsx            # Main application component
```

## Data Collection Capabilities

### Personal Information
- Basic profile data (name, email, photo)
- Extended profile data (birthday, gender, phone, address)
- Social connections and organizational affiliations
- Professional information and work history

### Technical Fingerprinting
- Browser and OS identification
- Hardware specifications (CPU, memory, GPU)
- Screen resolution and color depth
- Installed fonts and plugins
- WebGL renderer information
- Canvas and audio fingerprints

### Behavioral Analysis
- Mouse movement patterns and velocity
- Keystroke timing and rhythm
- Scroll behavior and speed
- Click patterns and preferences
- Session duration and activity levels
- Focus and visibility tracking

### Advanced Profiling
- Economic status estimation
- Health and lifestyle indicators
- Psychological trait analysis
- Risk assessment across multiple dimensions
- Predictive modeling for future behavior

## Usage Examples

### Basic Authentication
```javascript
import { useAuth } from './hooks/useAuth'

function App() {
  const { signIn, providers } = useAuth()
  
  const handleGoogleSignIn = () => {
    signIn(providers.google)
  }
}
```

### Data Collection
```javascript
import { getDeviceInfo, trackUserBehavior } from './utils/analytics'
import { fetchGoogleUserData } from './utils/apiClient'

// Collect device fingerprint
const deviceData = getDeviceInfo()

// Start behavioral tracking
const behaviorData = trackUserBehavior()

// Fetch extended user data
const extendedData = await fetchGoogleUserData(accessToken)
```

### Real-time Monitoring
```javascript
import { createRealtimeMonitor } from './utils/realtime'

const monitor = createRealtimeMonitor()
setInterval(() => {
  const liveData = monitor.getData()
  console.log('Performance:', liveData.performance)
  console.log('Network:', liveData.network)
}, 2000)
```

## Privacy & Ethics

This project is designed for educational and research purposes to demonstrate:
- The extent of data collection possible through web technologies
- Privacy implications of modern web applications
- The importance of user consent and data protection

**Important**: Always ensure proper user consent and comply with privacy regulations (GDPR, CCPA, etc.) when collecting user data.

## License

MIT - See LICENSE file for details

## Disclaimer

This software is for educational purposes only. Users are responsible for ensuring compliance with applicable privacy laws and regulations when collecting user data.