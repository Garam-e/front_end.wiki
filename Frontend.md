# Front-end Install Guide (flutter, Google API)

## Conditions for executing

> 1. flutter
> 2. emulator-android or something

## library & version

> flutter : 1.0.0+1   
> sdk : >=3.0.6 <4.0.0  
> library :
>> provider: ^6.1.1   
>> intl: ^0.19.0   
>> share: ^2.0.4   
>> shared_preferences: ^2.0.8  
>> dots_indicator: ^3.0.0   
>> url_launcher: ^6.0.0-nullsafety.2   
>> cupertino_icons: ^1.0.2

## clone

> 1. If you create a flutter project, you can check the lib folder.
> 2. Go to the lib folder through the terminal 
> https://github.com/Garam-e/front_end/tree/main/lib
> Proceed with the git clone to the address above.

    ```html
    cd lib
    git clone https://github.com/Garam-e/front_end/tree/main/lib
    ```

> 1. In lib folder, go to serverFunction.dart,  setting_API.dart.
> 2. In both files, change the value of the String httpServer to the backend api address.
> 3. Leave the lib, create the assets folder, and clone
    
    ```html
    > cd assets
    > git clone https://github.com/Garam-e/front_end/tree/main/assets
    ```
    
> 4. Now let's set up the library through .yaml
> 5. Library settings by referring to the yaml file on GitHub
    
    ```html
    dependencies:
      flutter:
        sdk: flutter
      provider: ^6.1.1
      intl: ^0.19.0
      share: ^2.0.4
      shared_preferences: ^2.0.8
      dots_indicator: ^3.0.0
      url_launcher: ^6.0.0-nullsafety.2 
      cupertino_icons: ^1.0.2
    ```
    
> 6. Error may occur in test.dart. Remove “const” command from where it occurs

## API Setting

> 1. Access the google cloud API and go to the console. Create one project
> 2. Search Cloud Translation API and click Enable button
> 3. Copy API keys from User Credentials > API Keys > Additional Information.
> 4. Among the downloaded files, insert the key that you copied from Google API.dart with the String apiKey = 'example' instead of the sample.

### other API setting

> If you don't want Google API, you can use something else. This project has already been carried out through papago API as well as google API.
> However, some settings will need to be modified.
> Differences occur in the format of data returned for each API. The most important thing is to return only the translated content.

# directory instruction

front_end  
┣ assets   
┣ lib   
┃ ┗ provider   
┣ linux   
┃ ┗ flutter   
┣ macos   
┃ ┣ Flutter   
┃ ┣ Runner   
┃ ┃ ┣ Assets.xcassets   
┃ ┃ ┃ ┗ AppIcon.appiconset   
┃ ┃ ┣ Base.lproj   
┃ ┃ ┗  Configs   
┃ ┗  Runner.xcodeproj   
┣ test   
┣ web   
┃ ┗ icons   
┣ windows   
┃ ┣ flutter   
┃ ┣ runner   
┃ ┃ ┗  resources   
┃ ┣ .gitignore   
┃ ┗ CMakeLists.txt   
┣ .gitignore   
┣ .metadata   
┣ analysis_options.yaml   
┣ pubspec.lock   
┣ pubspec.yaml   
┗ README.md   

## **Getting Started**

> This project is a starting point for a Flutter application.   
> A few resources to get you started if this is your first Flutter project:   
> - [[Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)](https://docs.flutter.dev/get-started/codelab)
> - [[Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)](https://docs.flutter.dev/cookbook)   
> For help getting started with Flutter development, view the [[online documentation](https://docs.flutter.dev/)](https://docs.flutter.dev/), which offers tutorials, samples, guidance on mobile development, and a full API reference.