# TrueVision - Deepfake Detection App

A Flutter mobile application designed to detect deepfake videos using advanced machine learning models. TrueVision analyzes uploaded videos and provides real-time detection results with confidence scores.

## 🎯 Features

- **Video Upload**: Select videos from device gallery
- **Real-time Analysis**: Upload videos for deepfake detection
- **Confidence Scoring**: Get detailed confidence percentages for detection results
- **Video Preview**: Preview selected videos before analysis
- **Cross-platform**: Supports Android, iOS, Web, Windows, macOS, and Linux
- **Modern UI**: Clean and intuitive user interface with purple and blue theme

## 🛠️ Technology Stack

- **Framework**: Flutter (Dart SDK >=3.4.3)
- **Backend Integration**: HTTP API communication
- **Video Processing**: Video player and thumbnail generation
- **Image Processing**: Image picker and manipulation
- **Permissions**: Storage and camera access handling

## 📱 Supported Platforms

- ✅ Android
- ✅ iOS  
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (>=3.4.3)
- Dart SDK
- Android Studio / VS Code with Flutter extensions
- Backend API server running on `http://192.168.1.13:3000/api`

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DeepfakeDetector
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure backend API**
   - Update the API endpoint in `lib/main.dart` (line 83)
   - Ensure your backend server is running on the specified URL

4. **Run the application**
   ```bash
   flutter run
   ```

### Backend Setup

The app requires a backend API server that accepts video uploads and returns detection results. The expected API format:

**Request**: POST to `/api` with video file
**Response**: JSON with `output` (REAL/FAKE) and `confidence` (percentage)

## 📦 Dependencies

### Core Dependencies
- `flutter`: SDK framework
- `cupertino_icons`: iOS-style icons
- `image_picker`: Video/image selection from gallery
- `tflite_flutter`: TensorFlow Lite integration
- `path_provider`: File system access
- `flutter_native_image`: Image processing
- `image`: Image manipulation
- `http`: API communication
- `video_player`: Video playback
- `video_thumbnail`: Video thumbnail generation
- `permission_handler`: Runtime permissions

### Development Dependencies
- `flutter_test`: Testing framework
- `flutter_lints`: Code quality and linting

## 🎨 User Interface

The app features a modern design with:
- **Color Scheme**: Purple and blue gradient theme
- **Navigation**: Simple single-screen interface
- **Video Preview**: Aspect ratio-preserved video display
- **Interactive Controls**: Play/pause, analyze, and replay buttons
- **Result Display**: Large, color-coded results (green for REAL, red for FAKE)
- **Loading States**: Smooth loading indicators during processing

## 🔧 Configuration

### API Endpoint
Update the backend URL in `lib/main.dart`:
```dart
Uri.parse('http://192.168.1.13:3000/api')
```

### Permissions
The app requests storage permissions for video access. Ensure proper permission handling in:
- Android: `android/app/src/main/AndroidManifest.xml`
- iOS: `ios/Runner/Info.plist`

## 📱 Usage

1. **Launch the app** - TrueVision opens with instructions
2. **Select Video** - Tap "Pick Video" to choose from gallery
3. **Preview** - Review the selected video with play/pause controls
4. **Analyze** - Tap the search icon to upload and analyze
5. **View Results** - See detection result with confidence percentage

## 🏗️ Project Structure

```
lib/
├── main.dart              # Main application file
├── widgets/               # Custom UI components
└── services/              # API and business logic

android/                   # Android-specific configuration
ios/                       # iOS-specific configuration
web/                       # Web-specific configuration
windows/                   # Windows-specific configuration
macos/                     # macOS-specific configuration
linux/                     # Linux-specific configuration
```

## 🔍 Key Components

- **DeepfakeDetector**: Main stateful widget managing video analysis
- **TextWall**: Instructional UI component
- **VideoPlayerController**: Handles video playback and controls
- **HTTP Client**: Manages API communication for video upload

## 🚨 Important Notes

- **Backend Dependency**: The app requires a running backend server for deepfake detection
- **Network Access**: Ensure device has internet connectivity for API calls
- **Video Format**: Supported formats depend on device capabilities
- **Performance**: Large video files may take longer to process

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Team

**Sinister 6** - Development Team

## 🔮 Future Enhancements

- [ ] Real-time camera detection
- [ ] Batch video processing
- [ ] Offline detection capabilities
- [ ] Enhanced result visualization
- [ ] Export detection reports
- [ ] Multi-language support

## 📞 Support

For support and questions, please open an issue in the repository or contact the development team.

---

**TrueVision** - Detecting the truth in a world of deepfakes 🎭✨
