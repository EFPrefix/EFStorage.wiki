## Import

Depending on how you have integrated EFStorage, the import statement is slightly different

### Swift Package Manager

You'll need to import each module that you want to use, like this:

```swift
import EFStorageUserDefaults
import EFStorageKeychainAccess
```

### Cocoapods

All subspecs are combined into one single module:

```swift
import EFStorage
```
