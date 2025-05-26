Prerequisites

Create an Expo account
Install EAS CLI:
npm install -g eas-cli

🚀 Building APK using EAS Build
Login to your Expo account
eas login

Configure EAS build
eas build:configure

Initiate Android build
eas build -p android --profile preview

For production:
eas build -p android --profile production

(Optional) Prebuild if required
If you’re using the bare workflow:
npx expo prebuild --skip-dependency-update react-native,react

🔐 Generating a Keystore
To sign your app manually, generate a keystore:
keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000

📌 Provide the following info:

First and Last Name:    Sanjay Kumar
Organizational Unit:    IT Department
Organization Name:      Bytegrow Technologies
City or Locality:       Jaipur
State or Province:      Rajasthan
Country Code:           IN

🧪 Convert .aab to .apk (Universal APK)
Download the .aab file from Expo build, then run:

java -jar bundletool-all-1.17.1.jar build-apks \
  --bundle=your-app.aab \
  --output=rentalx.apks \
  --mode=universal \
  --ks=my-release-key.keystore \
  --ks-key-alias=my-key-alias \
  --ks-pass=pass:sanjay@123 \
  --key-pass=pass:sanjay@123

📦 Extract the APK from the .apks:
unzip rentalx.apks
Your final APK will be located at:
rentalx.apks/universal.apk

✅ Summary: Steps to Build APK
Create Expo account

Install EAS CLI

Login using eas login

Run eas build:configure

Run eas build -p android --profile production

Convert .aab to .apk using bundletool

