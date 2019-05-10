### iOS持久化方式有哪些

持久化分为两类：沙盒内和沙盒外

##### 沙盒内

###### NSKeyedArchiver

只要遵循了NSCoding协议并正确实现了initWithCoder和encodeWithCoder方法的类都可以通过NSKeyedArchiver来序列化。归档使用archiveRootObject，解归档使用unarchiveObjectWithFile；需要指定文件路径。

###### NSUserDefaults

\[NSUserDefaults standardUserDefaults\]获取NSUserDefaults对象，以key-value方式进行持久化操作。

###### plist

写入使用writeToFile，读取使用xxxWithContentsOfFile；需要指定文件路径。

###### 数据库

数据库无疑是大量数据最好的持久化方案，数据库目前有：sqlite、CoreData和Realm等。这里就不用回答FMDB它只是封装了sqlite而已。

###### 文件

这里要和plist区分一下，plist方式是字典/数组数据格式写入文件；而这里的文件方式不限数据格式。

##### 沙盒外

###### KeyChain

沙盒内的方式在应用被删除后数据都会丢失，如果想要不丢失则需要使用KeyChain。

KeyChain本质是一个sqlite数据库，其保存的所有数据都是加密过的。

KeyChain分为私有和公有，公有则需要指定group，一个group中的应用可以共享此KeyChain。

[https://www.jianshu.com/p/c891395b6b0d](https://www.jianshu.com/p/c891395b6b0d)

#### Keychain的使用

##### **根据特定的Service创建一个用于操作KeyChain的Dictionary**

```c
+ (NSMutableDictionary *)keyChainQueryDictionaryWithService:(NSString *)service{
    NSMutableDictionary *keyChainQueryDictaionary = [[NSMutableDictionary alloc]init];
    [keyChainQueryDictaionary setObject:(id)kSecClassGenericPassword forKey:(id)kSecClass];
    [keyChainQueryDictaionary setObject:service forKey:(id)kSecAttrService];
    [keyChainQueryDictaionary setObject:service forKey:(id)kSecAttrAccount];
    return keyChainQueryDictaionary;
}
```

**添加数据**

```c
+ (BOOL)addData:(id)data forService:(NSString *)service{
    NSMutableDictionary *keychainQuery = [self keyChainQueryDictionaryWithService:service];
    SecItemDelete((CFDictionaryRef)keychainQuery);
    [keychainQuery setObject:[NSKeyedArchiver archivedDataWithRootObject:data] forKey:(id)kSecValueData];
    OSStatus status= SecItemAdd((CFDictionaryRef)keychainQuery, NULL);
    if (status == noErr) {
        return YES;
    }
    return NO;
}
```

**搜索数据**

```c
+ (id)queryDataWithService:(NSString *)service {
    id result;
    NSMutableDictionary *keyChainQuery = [self keyChainQueryDictionaryWithService:service];
    [keyChainQuery setObject:(id)kCFBooleanTrue forKey:(id)kSecReturnData];
    [keyChainQuery setObject:(id)kSecMatchLimitOne forKey:(id)kSecMatchLimit];
    CFDataRef keyData = NULL;
    if (SecItemCopyMatching((CFDictionaryRef)keyChainQuery, (CFTypeRef *)&keyData) == noErr) {
        @try {
            result = [NSKeyedUnarchiver  unarchiveObjectWithData:(__bridge NSData *)keyData];
        }
        @catch (NSException *exception) {
            NSLog(@"不存在数据");
        }
        @finally {

        }
    }
    if (keyData) {
        CFRelease(keyData);
    }
    return result;
}
```

**更新数据**

```c
+ (BOOL)updateData:(id)data forService:(NSString *)service{
    NSMutableDictionary *searchDictionary = [self keyChainQueryDictionaryWithService:service];

    if (!searchDictionary) {
        return NO;
    }

    NSMutableDictionary *updateDictionary = [[NSMutableDictionary alloc] init];
    [updateDictionary setObject:[NSKeyedArchiver archivedDataWithRootObject:data] forKey:(id)kSecValueData];
    OSStatus status = SecItemUpdate((CFDictionaryRef)searchDictionary,
                                    (CFDictionaryRef)updateDictionary);
    if (status == errSecSuccess) {
        return YES;
    }
    return NO;
}
```

**删除数据**

```c
+ (BOOL)deleteDataWithService:(NSString *)service{
    NSMutableDictionary *keyChainDictionary = [self keyChainQueryDictionaryWithService:service];
    OSStatus status = SecItemDelete((CFDictionaryRef)keyChainDictionary);
    if (status == noErr) {
        return YES;
    }
    return NO;
}
```

**Keychain 共享数据**

先开启Keychain share,选中项目的Target -&gt;Capabilities -&gt;Keychain Groups。打开这个选项。

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/292950-1deb888015174cf8.png)

同时在你的项目会生成一个entitlements文件。里面会有Access group，值应该是

`$(AppIdentifierPrefix)cn.xxx.KeyChainLearn`

`AppIdentifierPrefix`表示发布者的一个身份，这个可以在苹果开发者后台可以找得到。可以从在Info.plist文件中新增一组key-value

```
Key: AppIdentifierPrefix
Value: $(AppIdentifierPrefix)
```

最后创建Keychain Item的时候，需要指定的相应的group

```c
NSString *perfix = [[[NSBundle mainBundle]infoDictionary]objectForKey:@"AppIdentifierPrefix"];
NSString *groupString = [NSString stringWithFormat:@"%@cn.xiaozhi.KeyChainLearn",perfix];
[keyChainQueryDictaionary setObject:groupString forKey:(id)kSecAttrAccessGroup];
```

在保存一些重要的信息的时候，我们可以使用Keychain，但不是绝对安全的，可以把数据加密后再放在Keychain。Keychain还可以通过iCloud备份跟跨设备共享。

[https://www.jianshu.com/p/bf6b42470bba](https://www.jianshu.com/p/bf6b42470bba)