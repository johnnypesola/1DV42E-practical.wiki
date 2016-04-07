# Kort introduktion

Nedan följer en anvisning vad du behöver installera för att få igång en utvecklingsmiljö för att utveckla denna mobilapp i `react-native`. Denna guide är ett komplement till den [officiella guiden](https://facebook.github.io/react-native/docs/getting-started.html#content) som inte är komplett. Det krävs en hel del extra inställningar som upptäcktes efter en del `trial and error`.

Allt är testat på windows 7.

## 1. Vad du behöver för utrustning (Android)

- En Android smartphone
- En usb kabel så att du kan ansluta telefonen till datorn.

## 2. Mjukvara att installera

- [Android SDK](http://developer.android.com/sdk/index.html#Other)
- [Python 2.7.X](https://www.python.org/downloads/)
- Drivrutiner så att din dator kan hitta din smarttelefon.
- Visual Studio
- Node.js

## 3. React native

Installera react native genom följande kommando i en terminal: `npm install -g react-native-cli`

## 4. Android SDK specifikt

Efter att Android SDK lagts in, öppna programmet `Android SDK Manager`.

Se till att installera följande paket:
- Tools > Android SDK Tools
- Tools > Android SDK Platform-Tools
- Tools > Android SDK Build-Tools (23.0.3)
- Tools > Android SDK Build-Tools (23.0.2)
- Tools > Android SDK Build-Tools (23.0.1)
- Android 6.0 (API 23) > Allt
- Android 5.1.1 (API 22) > Allt
- Extras > Local Maven repository for Support Libraries
- Extras > Android Support Library
- Extras > Android Support Repository
- Extras > Google Play services
- Extras > Google Repository
- Extras > Google USB Driver

## 5. Java JDK

- Du behöver ladda ner och installera Java Development Kit. [Ladda ner det här](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## 6. node-gyp

Följ anvisningarna för att installera node gyp.
https://github.com/nodejs/node-gyp

Det här brukar krångla. Ofta behöver man installera "Visual C++ components" i Visual studio.

## 7. Inställningar att göra i Windows

- Lägg till sökväg till python i miljövariabler om det behövs. Lägg till `C:\Python27` i `PATH`. Sökvägen kan vara en annan på din dator.
- Lägg till sökväg till java i miljövariabler om det behövs. Skapa en ny miljövariabel `JAVA_HOME` som pekar till `%PROGRAMFILES%\Java\jdk1.8.0_77`. Sökvägen kan vara en annan på din dator.
- Lägg till sökväg till android sdk i miljövariabler om det behövs. `C:\Users\[Ditt användarnamn]\AppData\Local\Android\android-sdk\platform-tools`
- Skapa en ny miljövariabel `ANDROID_HOME` som pekar till `C:\Users\[Ditt användarnamn]\AppData\Local\Android\android-sdk`. Sökvägen kan vara en annan på din dator.

## 8. Klona github repositoriet

- Kör kommandot `git clone https://github.com/johnnypesola/1DV42E-practical.git` om du inte redan gjort det.
- Kör kommandot `git checkout dev` för att byta till dev branchen.
- Kör kommandot `npm install -g react-native-cli` för att installera react native klienten. Här kan det dyka upp problem som jag missade att anteckna lösningar till. Googla efter lösningar.
- Kör kommandot `npm install` för att installera övriga beroenden.

## 9. Kommandon att köra för att testa på Android

- Det första du måste göra är att sätta telefonen i usb-felsökningsläge. [Se denna video](https://www.youtube.com/watch?v=Ucs34BkfPB0)
- Anslut telefonen till datorn med en usb kabel och kör kommandot `adb devices` för att lista anslutna android enheter. Om  din telefon inte står med så se till att du har rätt drivrutiner installerade.
- Se till att du har en kommando prompt öppen i mappen `frontend\BookingSystemApp`
- Följande kommando gör det möjligt för react-native appen att kommunicera med debug servern som senare startas på din dator. Körs endast en gång: `adb reverse tcp:8081 tcp:8081`
- Startar debug server på din dator som appen kommunicerar med: `react-native start`
- Genererar och installerar appen på telefonen: `react-native run-android`

Nu har din android telefon appen `BookingSystemApp` installed. Starta den och hoppas på att inga felmeddelandet dyker upp.