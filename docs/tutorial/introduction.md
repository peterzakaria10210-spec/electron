{
  "name": "html-desktop-mobile-app",
  "version": "1.0.0",
  "description": "HTML app packaged with Electron and Capacitor",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build:exe": "electron-builder --win --x64",
    "cap:sync": "npx cap sync android",
    "cap:open": "npx cap open android"
  },
  "build": {
    "appId": "com.example.htmlapp",
    "productName": "MyHtmlApp",
    "directories": {
      "output": "dist-exe"
    },
    "files": [
      "main.js",
      "package.json",
      "www/**/*"
    ],
    "win": {
      "target": [
        "nsis"
      ]
    }
  },
  "dependencies": {
    "@capacitor/android": "^6.0.0",
    "@capacitor/cli": "^6.0.0",
    "@capacitor/core": "^6.0.0"
  },
  "devDependencies": {
    "electron": "^31.0.0",
    "electron-builder": "^24.13.3"
  }
}[index.html](https://github.com/user-attachments/files/36867376/index.html)
