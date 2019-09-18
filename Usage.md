## As `@propertyWrapper`

```swift
@EFStorageUserDefaults(forKey: "someKey", defaultsTo: "Default Value")
var someValueToBeStoredInUserDefaults: String
```

## Through `@dynamicMemberLookup`

```swift
let someReference: EFStorageUserDefaultsRef<String> = UserDefaults.efStorage.someKey
```

this is equivalent to

```swift
let someReference = EFStorageUserDefaultsRef<String>.forKey("someKey")
```

and you can access the value stored in `UserDefaults.standard` by

```swift
someReference.content
```

which can be simplified as

```swift
UserDefaults.efStorage.someKey as String?
```

and assign the content through

```swift
UserDefaults.efStorage.someKey = "OwO"
```

## Non-default Container

Should you need to use a different instance, you can do that too

```swift
@EFStorageUserDefaults(forKey: "anotherKey", defaultsTo: true, 
                       in: UserDefaults.standard, 
                       persistDefaultContent: true)
var inAnotherStorage: Bool

UserDefaults.standard.efStorage.anotherKey // either content or the reference to it

EFStorageUserDefaultsRef<Bool>.forKey("anotherKey", in: UserDefaults.standard)
```

Or, if you want to replace the default container for all, try this:

```swift
extension UserDefaults {
    private static let appGroup = UserDefaults(
        suiteName: kSecAttrAccessGroup as String
    )
    
    @_dynamicReplacement(for: makeDefault())
    class func makeDefaultForAppGroup() -> Self {
        return (UserDefaults.appGroup as? Self) ?? makeDefault()
    }
}
```

## Supported Containers

As of now, we offer support for `UserDefaults` and `Keychain` (provided by `KeychainAccess`).
You can combine them to form a new type of container, or to support previous keys.

```swift
@EFStorageComposition(
    EFStorageUserDefaults(forKey: "isNewUser", defaultsTo: false),
    EFStorageKeychainAccess(forKey: "isNewUser", defaultsTo: false))
var isNewUser: Bool

@SomeEFStorage(
    EFStorageKeychainAccess(forKey: "paidBefore", defaultsTo: false)
    + EFStorageUserDefaults(forKey: "paidBefore", defaultsTo: false)
    + EFStorageUserDefaults(forKey: "oldHasPaidBeforeKey",
                            defaultsTo: true,
                            persistDefaultContent: true))
var hasPaidBefore: Bool
```

To migrate from another data type, you can use a migrator

```swift
@EFStorageComposition(
    EFStorageUserDefaults<String>(forKey: "sameKey",
                                  defaultsTo: "Nah"),
    EFStorageMigrate(
        from: EFStorageUserDefaults<Int>(
            forKey: "sameKey",
            defaultsTo: 1551,
            persistDefaultContent: true),
        by: { number in String(number) }
    )
)
var mixedType: String
```

## More Storables

While EFStorage provides extension on common types you may want to store, 
there are times when you need to make some other types storable.
You can look at the source code of EFStorage to see how we did it,
and these are the protocols you may want to adopt:

### KeychainAccess

```swift
public protocol KeychainAccessStorable {
    func asKeychainAccessStorable() -> Result<AsIsKeychainAccessStorable, Error>
    static func fromKeychain(_ keychain: Keychain, forKey key: String) -> Self?
}
```

Since `KeychainAccess` only supports `String` or `Data`, you have to convert it to one of those

```swift
public enum AsIsKeychainAccessStorable {
    case string(String)
    case data(Data)
}
```

### UserDefaults

```swift
public protocol UserDefaultsStorable {
    func asUserDefaultsStorable() -> Result<AsIsUserDefaultsStorable, Error>
    static func fromUserDefaults(_ userDefaults: UserDefaults, forKey key: String) -> Self?
}
```

`UserDefaults` is interesting, because it takes `Any`. Every type that you might 
expect to save in `UserDefaults` directly has adopted the `AsIsUserDefaultsStorable` protocol, 
so don't conform to it unless you know what you are doing.

```swift
public protocol AsIsUserDefaultsStorable: UserDefaultsStorable { }
```

### YYCache

```swift
public protocol YYCacheStorable {
    func asYYCacheStorable() -> Result<NSCoding, Error>
    static func fromYYCache(_ yyCache: YYCache, forKey key: String) -> Self?
}
```

`YYCache` only takes types conforming to `NSCoding`, so that's easy.

## Assertion Failures

EFStorage traps through `assertionFailure` when types fail to convert to some storable,
which means it only crashes for `DEBUG` and not for production (it just don't do anything).
You can swizzle `onConversionFailure`/`onStorageFailure` methods using `@_dynamicReplacement(for:)`
to provide your own, custom logic around error handling.
