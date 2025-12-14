# DataHarvest Pro

Advanced user intelligence platform built with React and Firebase.

## Features

- Multi-provider OAuth authentication (Google, GitHub)
- Real-time user data collection and analysis
- Device fingerprinting and behavioral tracking
- Predictive analytics and risk assessment
- Privacy-focused data handling

## Installation

```bash
git clone https://github.com/your-username/dataharvest-pro.git
cd dataharvest-pro
npm install
npm run dev
```

## Environment Setup

Create `.env` file:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

## Tech Stack

- React 19
- Firebase Auth & Firestore
- Vite
- Modern JavaScript

## Usage

```javascript
import { auth, googleProvider } from './src/fairbase/fairbase.init.js'
import { signInWithPopup } from 'firebase/auth'

const signIn = () => signInWithPopup(auth, googleProvider)
```

## License

MIT