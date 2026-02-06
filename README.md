Project Title
Copratector: Smart Sun-Dried Copra Drying Rack Monitoring App
Description
Copratector is a mobile application designed to support a smart IoT-based copra drying rack. The system helps coconut farmers monitor environmental conditions during the sun-drying process and receive alerts about rain, dew, mold risk, and pest activity.
Traditional copra drying requires constant manual monitoring and is highly affected by weather and pests. This application provides real-time monitoring, notifications, and historical data tracking to help farmers protect their copra, reduce post-harvest losses, and improve product quality.

Technologies Used
Mobile App
Flutter
Dart
IoT & Hardware
ESP32 Microcontroller
Rain Sensor
Temperature & Humidity Sensor (DHT22)
PIR Motion Sensor
Motorized Rack System
Cloud Platform
Firebase (Realtime Database / Firestore)
Firebase Cloud Messaging (Push Notifications)
Connectivity
Wi-Fi / Bluetooth communication between IoT device and mobile app
Features
User Features
User authentication (Login/Register)
Real-time environmental monitoring
Live rack status monitoring
Historical drying data visualization
Pest activity logs
Alert notifications
Monitoring Features
Temperature and humidity tracking
Rain detection alerts
Nighttime dew detection alerts
Mold risk warnings
Pest detection alerts
System Status
Drying Mode indicator
Protected Mode indicator
Night Mode indicator
Rack panel position status
Installation Instructions


Clone the Repository
git clone https://github.com/yourusername/copratector-app.git
cd copratector-app


Install Dependencies
flutter pub get


Run the App
flutter run


Make sure you have:
Flutter SDK installed
Android Studio or VS Code configured
An emulator or physical device connected
Setup
Firebase Cloud Setup
Go to Firebase Console
Create a new project: Copratector
Enable:
Authentication (Email/Password)
Firestore Database or Realtime Database
Firebase Cloud Messaging
Download google-services.json
Place it inside:
android/app/google-services.json
IoT Device Setup
Connect sensors to ESP32:
Rain Sensor → Rain detection
DHT22 → Temperature & Humidity
PIR Sensor → Pest detection
Motor Driver → Rack control
Install Arduino IDE libraries:
WiFi.h
Firebase ESP Client
DHT Sensor Library
Configure Wi-Fi credentials and Firebase keys inside the ESP32 code.
Upload code to ESP32.
Ensure the ESP32 sends data to Firebase.
App + IoT Integration
Once the ESP32 is sending data:
Launch the mobile app
Login to your account
The dashboard will display real-time sensor readings and alerts automatically.
