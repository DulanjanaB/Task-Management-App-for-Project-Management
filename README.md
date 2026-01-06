# Task Management App for Project Management

A React Native mobile application for managing tasks and sticky notes efficiently.

## Features

- 📝 Create, edit, and delete sticky notes
- 🎨 Color-coded notes with 8 different colors
- 📂 Categorize notes (General, Todo, Ideas, Important, Meeting)
- 🔍 Filter notes by category
- 💾 Persistent storage using AsyncStorage
- 📱 Cross-platform (iOS, Android, Web)

## Tech Stack

- **React Native** - Mobile framework
- **Expo** - Development platform
- **AsyncStorage** - Local data persistence

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI

### Installation

1. Clone the repository:
```bash
git clone https://github.com/DulanjanaB/Task-Management-App-for-Project-Management.git
cd Task-Management-App-for-Project-Management
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Run on your device:
   - Scan the QR code with Expo Go app (Android/iOS)
   - Press `a` for Android emulator
   - Press `i` for iOS simulator
   - Press `w` for web browser

## Project Structure

```
├── App.js          # Main application component
├── app.json        # Expo configuration
├── eas.json        # EAS Build configuration
├── index.js        # Entry point
├── package.json    # Dependencies and scripts
└── assets/         # Static assets (images, fonts)
```

## Usage

- **Add Note**: Tap the "+" button to create a new note
- **Edit Note**: Tap on any note to edit it
- **Delete Note**: Long press on a note to delete it
- **Filter**: Use category tabs to filter notes
- **Color Selection**: Choose from 8 different colors when creating/editing notes

## License

This project is licensed under the 0BSD License.

## Author

Dulanjana B

---

Made with ❤️ using React Native and Expo
