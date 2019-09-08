To integrate EFStorage into your project, you can use 

## Swift Package Manager

```swift

dependencies: [
    .package(url: "https://github.com/EFPrefix/EFStorage.git", .upToNextMajor(from: "0.0.2"))
],
targets: [
    .target(
        name: "YourTarget",
        dependencies: ["EFStorageCore", "EFStorageUserDefaults"/*, ...*/]),
]
```

Each individual component is its own module, so you'll need to import each module that you want to use like this:

```swift
import EFStorageUserDefaults
import EFStorageKeychainAccess
```

## CocoaPods

```ruby
pod 'EFStorage', :git=>'https://github.com/EFPrefix/EFStorage.git'
# or, specify subspecs that you are interested in:
pod 'EFStorage/UserDefaults', :git=>'https://github.com/EFPrefix/EFStorage.git'
```

Since all subspecs are combined into one single module, you just need to import that:

```swift
import EFStorage
```
