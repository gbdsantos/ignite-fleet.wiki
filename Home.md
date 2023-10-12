Welcome to the ignite-fleet wiki!

Executed commands and used librarys.

```Bash
# Create new project, select Blank (TypeScript)
npx create-expo-app ignite-fleet --template 
```

```Bash
# ID Android and iOS
npx expo prebuild
npx expo run:Android
cd android && ./gradlew signingReport && cd ..
```

```Bash
# Install actually Google provider
npx expo install @react-native-google-signin/google-signin
```

```Bash
# Install RealmDB
npm install realm
npm install @realm/react

# phosphor-react-native
npx expo install react-native-svg # Install Expo SVG to able use phosphor-icons
npm install --save phosphor-react-native

# Install Expo Image
npx expo install expo-image

# Install react-navigation
npm install @react-navigation/native
```