<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [AesEncryption](#T-MarkSFrancis-Security-AesEncryption 'MarkSFrancis.Security.AesEncryption')
  - [BlockBitSize](#F-MarkSFrancis-Security-AesEncryption-BlockBitSize 'MarkSFrancis.Security.AesEncryption.BlockBitSize')
  - [KeyBitSize](#F-MarkSFrancis-Security-AesEncryption-KeyBitSize 'MarkSFrancis.Security.AesEncryption.KeyBitSize')
  - [CreateRandomKey()](#M-MarkSFrancis-Security-AesEncryption-CreateRandomKey 'MarkSFrancis.Security.AesEncryption.CreateRandomKey')
  - [Decrypt(encryptedData,key)](#M-MarkSFrancis-Security-AesEncryption-Decrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.AesEncryption.Decrypt(System.Byte[],System.Byte[])')
  - [Encrypt(data,key)](#M-MarkSFrancis-Security-AesEncryption-Encrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.AesEncryption.Encrypt(System.Byte[],System.Byte[])')
- [DuplicateHashVersionException](#T-MarkSFrancis-Security-Passwords-DuplicateHashVersionException 'MarkSFrancis.Security.Passwords.DuplicateHashVersionException')
  - [#ctor(message)](#M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-String- 'MarkSFrancis.Security.Passwords.DuplicateHashVersionException.#ctor(System.String)')
  - [#ctor(info,context)](#M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'MarkSFrancis.Security.Passwords.DuplicateHashVersionException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [ErrorFactoryExtensions](#T-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions 'MarkSFrancis.Security.Extensions.ErrorFactoryExtensions')
- [ErrorFactoryExtensions](#T-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions 'MarkSFrancis.Security.Passwords.Extensions.ErrorFactoryExtensions')
  - [InvalidHashConfiguration(factory,hashLength,hashLengthShouldBe,generatorVersion)](#M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidHashConfiguration-MarkSFrancis-ErrorFactory,System-Int32,System-Int32,System-Int32- 'MarkSFrancis.Security.Extensions.ErrorFactoryExtensions.InvalidHashConfiguration(MarkSFrancis.ErrorFactory,System.Int32,System.Int32,System.Int32)')
  - [InvalidSaltSize(factory,saltLengthShouldBe,saltLengthWas)](#M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidSaltSize-MarkSFrancis-ErrorFactory,System-Int32,System-Int32- 'MarkSFrancis.Security.Extensions.ErrorFactoryExtensions.InvalidSaltSize(MarkSFrancis.ErrorFactory,System.Int32,System.Int32)')
  - [DuplicateHashVersion(factory,hashVersion)](#M-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions-DuplicateHashVersion-MarkSFrancis-ErrorFactory,System-Int32- 'MarkSFrancis.Security.Passwords.Extensions.ErrorFactoryExtensions.DuplicateHashVersion(MarkSFrancis.ErrorFactory,System.Int32)')
- [IAsymmetricEncryption](#T-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption 'MarkSFrancis.Security.Interfaces.IAsymmetricEncryption')
  - [CreateRandomKeys(publicKey,privateKey)](#M-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'MarkSFrancis.Security.Interfaces.IAsymmetricEncryption.CreateRandomKeys(System.Byte[]@,System.Byte[]@)')
- [IEncryption](#T-MarkSFrancis-Security-Interfaces-IEncryption 'MarkSFrancis.Security.Interfaces.IEncryption')
  - [Decrypt(encryptedData,key)](#M-MarkSFrancis-Security-Interfaces-IEncryption-Decrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Interfaces.IEncryption.Decrypt(System.Byte[],System.Byte[])')
  - [Encrypt(data,key)](#M-MarkSFrancis-Security-Interfaces-IEncryption-Encrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Interfaces.IEncryption.Encrypt(System.Byte[],System.Byte[])')
- [IEncryptionExtensions](#T-MarkSFrancis-Security-Extensions-IEncryptionExtensions 'MarkSFrancis.Security.Extensions.IEncryptionExtensions')
  - [Decrypt(encryption,data,key,encoding)](#M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Decrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-Byte[],System-Byte[],System-Text-Encoding- 'MarkSFrancis.Security.Extensions.IEncryptionExtensions.Decrypt(MarkSFrancis.Security.Interfaces.IEncryption,System.Byte[],System.Byte[],System.Text.Encoding)')
  - [Encrypt(encryption,data,key,encoding)](#M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Encrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-String,System-Byte[],System-Text-Encoding- 'MarkSFrancis.Security.Extensions.IEncryptionExtensions.Encrypt(MarkSFrancis.Security.Interfaces.IEncryption,System.String,System.Byte[],System.Text.Encoding)')
- [IHash](#T-MarkSFrancis-Security-Interfaces-IHash 'MarkSFrancis.Security.Interfaces.IHash')
  - [IterationCount](#P-MarkSFrancis-Security-Interfaces-IHash-IterationCount 'MarkSFrancis.Security.Interfaces.IHash.IterationCount')
- [IHashExtensions](#T-MarkSFrancis-Security-Extensions-IHashExtensions 'MarkSFrancis.Security.Extensions.IHashExtensions')
  - [Hash(encryption,data,salt,encoding)](#M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithSalt,System-String,System-Byte[],System-Text-Encoding- 'MarkSFrancis.Security.Extensions.IHashExtensions.Hash(MarkSFrancis.Security.Interfaces.IHashWithSalt,System.String,System.Byte[],System.Text.Encoding)')
  - [Hash(encryption,data,encoding)](#M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithoutSalt,System-String,System-Text-Encoding- 'MarkSFrancis.Security.Extensions.IHashExtensions.Hash(MarkSFrancis.Security.Interfaces.IHashWithoutSalt,System.String,System.Text.Encoding)')
- [IHashWithoutSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt 'MarkSFrancis.Security.Interfaces.IHashWithoutSalt')
  - [Hash(data)](#M-MarkSFrancis-Security-Interfaces-IHashWithoutSalt-Hash-System-Byte[]- 'MarkSFrancis.Security.Interfaces.IHashWithoutSalt.Hash(System.Byte[])')
- [IHashWithSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithSalt 'MarkSFrancis.Security.Interfaces.IHashWithSalt')
  - [SaltBytesLength](#P-MarkSFrancis-Security-Interfaces-IHashWithSalt-SaltBytesLength 'MarkSFrancis.Security.Interfaces.IHashWithSalt.SaltBytesLength')
  - [GenerateSalt()](#M-MarkSFrancis-Security-Interfaces-IHashWithSalt-GenerateSalt 'MarkSFrancis.Security.Interfaces.IHashWithSalt.GenerateSalt')
  - [Hash(data,salt)](#M-MarkSFrancis-Security-Interfaces-IHashWithSalt-Hash-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Interfaces.IHashWithSalt.Hash(System.Byte[],System.Byte[])')
- [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion')
  - [HashBytesLength](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-HashBytesLength 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion.HashBytesLength')
  - [SaltBytesLength](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-SaltBytesLength 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion.SaltBytesLength')
  - [Version](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-Version 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion.Version')
  - [GenerateHash(password,salt)](#M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateHash-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion.GenerateHash(System.Byte[],System.Byte[])')
  - [GenerateSalt()](#M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateSalt 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion.GenerateSalt')
- [ISymmetricEncryption](#T-MarkSFrancis-Security-Interfaces-ISymmetricEncryption 'MarkSFrancis.Security.Interfaces.ISymmetricEncryption')
  - [CreateRandomKey()](#M-MarkSFrancis-Security-Interfaces-ISymmetricEncryption-CreateRandomKey 'MarkSFrancis.Security.Interfaces.ISymmetricEncryption.CreateRandomKey')
- [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager')
  - [#ctor(hashGenerators)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion[]- 'MarkSFrancis.Security.Passwords.PasswordHashManager.#ctor(MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion[])')
  - [#ctor(hashGenerators)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion}- 'MarkSFrancis.Security.Passwords.PasswordHashManager.#ctor(System.Collections.Generic.IEnumerable{MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion})')
  - [HashGeneratorServices](#P-MarkSFrancis-Security-Passwords-PasswordHashManager-HashGeneratorServices 'MarkSFrancis.Security.Passwords.PasswordHashManager.HashGeneratorServices')
  - [LatestGenerateHashService](#P-MarkSFrancis-Security-Passwords-PasswordHashManager-LatestGenerateHashService 'MarkSFrancis.Security.Passwords.PasswordHashManager.LatestGenerateHashService')
  - [AddHashGenerator(hashGenerator)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-AddHashGenerator-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion- 'MarkSFrancis.Security.Passwords.PasswordHashManager.AddHashGenerator(MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion)')
  - [GetHashGeneratorFromHash(hash)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-GetHashGeneratorFromHash-System-Byte[]- 'MarkSFrancis.Security.Passwords.PasswordHashManager.GetHashGeneratorFromHash(System.Byte[])')
  - [HashesMatch(hash1,hash2)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashesMatch-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Passwords.PasswordHashManager.HashesMatch(System.Byte[],System.Byte[])')
  - [HashPasswordWithLatestHashGenerator(password)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashPasswordWithLatestHashGenerator-System-String- 'MarkSFrancis.Security.Passwords.PasswordHashManager.HashPasswordWithLatestHashGenerator(System.String)')
  - [PasswordMatchesHash(password,hash)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-PasswordMatchesHash-System-String,System-Byte[]- 'MarkSFrancis.Security.Passwords.PasswordHashManager.PasswordMatchesHash(System.String,System.Byte[])')
  - [ShouldUpdateHash(hash)](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-ShouldUpdateHash-System-Byte[]- 'MarkSFrancis.Security.Passwords.PasswordHashManager.ShouldUpdateHash(System.Byte[])')
- [PasswordHashVersionZero](#T-MarkSFrancis-Security-Passwords-PasswordHashVersionZero 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero')
  - [#ctor()](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-#ctor 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.#ctor')
  - [HashBytesLength](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-HashBytesLength 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.HashBytesLength')
  - [IterationCount](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-IterationCount 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.IterationCount')
  - [SaltBytesLength](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-SaltBytesLength 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.SaltBytesLength')
  - [Version](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-Version 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.Version')
  - [GenerateHash(password,salt)](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateHash-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.GenerateHash(System.Byte[],System.Byte[])')
  - [GenerateSalt()](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateSalt 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero.GenerateSalt')
- [Pbkdf2Hash](#T-MarkSFrancis-Security-Pbkdf2Hash 'MarkSFrancis.Security.Pbkdf2Hash')
  - [#ctor(iterationCount)](#M-MarkSFrancis-Security-Pbkdf2Hash-#ctor-System-Int32- 'MarkSFrancis.Security.Pbkdf2Hash.#ctor(System.Int32)')
  - [HashBytesLength](#F-MarkSFrancis-Security-Pbkdf2Hash-HashBytesLength 'MarkSFrancis.Security.Pbkdf2Hash.HashBytesLength')
  - [IterationCount](#P-MarkSFrancis-Security-Pbkdf2Hash-IterationCount 'MarkSFrancis.Security.Pbkdf2Hash.IterationCount')
  - [SaltBytesLength](#P-MarkSFrancis-Security-Pbkdf2Hash-SaltBytesLength 'MarkSFrancis.Security.Pbkdf2Hash.SaltBytesLength')
  - [GenerateSalt()](#M-MarkSFrancis-Security-Pbkdf2Hash-GenerateSalt 'MarkSFrancis.Security.Pbkdf2Hash.GenerateSalt')
  - [Hash(data,salt)](#M-MarkSFrancis-Security-Pbkdf2Hash-Hash-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Pbkdf2Hash.Hash(System.Byte[],System.Byte[])')
- [RsaEncryption](#T-MarkSFrancis-Security-RsaEncryption 'MarkSFrancis.Security.RsaEncryption')
  - [KeyLength](#F-MarkSFrancis-Security-RsaEncryption-KeyLength 'MarkSFrancis.Security.RsaEncryption.KeyLength')
  - [PrivateKeySize](#F-MarkSFrancis-Security-RsaEncryption-PrivateKeySize 'MarkSFrancis.Security.RsaEncryption.PrivateKeySize')
  - [PublicKeySize](#F-MarkSFrancis-Security-RsaEncryption-PublicKeySize 'MarkSFrancis.Security.RsaEncryption.PublicKeySize')
  - [CreateRandomKeys(publicKey,privateKey)](#M-MarkSFrancis-Security-RsaEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'MarkSFrancis.Security.RsaEncryption.CreateRandomKeys(System.Byte[]@,System.Byte[]@)')
  - [Decrypt(encryptedData,privateKey)](#M-MarkSFrancis-Security-RsaEncryption-Decrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.RsaEncryption.Decrypt(System.Byte[],System.Byte[])')
  - [Encrypt(data,publicKey)](#M-MarkSFrancis-Security-RsaEncryption-Encrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.RsaEncryption.Encrypt(System.Byte[],System.Byte[])')
- [SecureRandomBytes](#T-MarkSFrancis-Security-SecureRandomBytes 'MarkSFrancis.Security.SecureRandomBytes')
  - [Generate(numberOfBytesToGenerate)](#M-MarkSFrancis-Security-SecureRandomBytes-Generate-System-Int32- 'MarkSFrancis.Security.SecureRandomBytes.Generate(System.Int32)')
- [Sha256Hash](#T-MarkSFrancis-Security-Sha256Hash 'MarkSFrancis.Security.Sha256Hash')
  - [#ctor(iterationCount)](#M-MarkSFrancis-Security-Sha256Hash-#ctor-System-Int32- 'MarkSFrancis.Security.Sha256Hash.#ctor(System.Int32)')
  - [HashBytesLength](#F-MarkSFrancis-Security-Sha256Hash-HashBytesLength 'MarkSFrancis.Security.Sha256Hash.HashBytesLength')
  - [IterationCount](#P-MarkSFrancis-Security-Sha256Hash-IterationCount 'MarkSFrancis.Security.Sha256Hash.IterationCount')
  - [Hash(data)](#M-MarkSFrancis-Security-Sha256Hash-Hash-System-Byte[]- 'MarkSFrancis.Security.Sha256Hash.Hash(System.Byte[])')

<a name='assembly'></a>
# MarkSFrancis.Security [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-MarkSFrancis-Security-AesEncryption'></a>
## AesEncryption [#](#T-MarkSFrancis-Security-AesEncryption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security

##### Summary

An AES symmetric encryption algorithm. Suitable for password protecting documents, but not suited for storing passwords or sending data to 3rd parties. Consider using [Pbkdf2Hash](#T-MarkSFrancis-Security-Pbkdf2Hash 'MarkSFrancis.Security.Pbkdf2Hash') for storing passwords, or [RsaEncryption](#T-MarkSFrancis-Security-RsaEncryption 'MarkSFrancis.Security.RsaEncryption') for sending data to 3rd parties. If you're using AES with passwords, you'll need to hash the passwords to the required length (see [KeyBitSize](#F-MarkSFrancis-Security-AesEncryption-KeyBitSize 'MarkSFrancis.Security.AesEncryption.KeyBitSize')). Consider using [Sha256Hash](#T-MarkSFrancis-Security-Sha256Hash 'MarkSFrancis.Security.Sha256Hash') for this

<a name='F-MarkSFrancis-Security-AesEncryption-BlockBitSize'></a>
### BlockBitSize `constants` [#](#F-MarkSFrancis-Security-AesEncryption-BlockBitSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The block size used by the internal AES algorithm. Commonly referred to in AES as "Initialization Vector" or "IV"

<a name='F-MarkSFrancis-Security-AesEncryption-KeyBitSize'></a>
### KeyBitSize `constants` [#](#F-MarkSFrancis-Security-AesEncryption-KeyBitSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The key used to encrypt and decrypt the data

<a name='M-MarkSFrancis-Security-AesEncryption-CreateRandomKey'></a>
### CreateRandomKey() `method` [#](#M-MarkSFrancis-Security-AesEncryption-CreateRandomKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a random secure key of length [KeyBitSize](#F-MarkSFrancis-Security-AesEncryption-KeyBitSize 'MarkSFrancis.Security.AesEncryption.KeyBitSize')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Security-AesEncryption-Decrypt-System-Byte[],System-Byte[]-'></a>
### Decrypt(encryptedData,key) `method` [#](#M-MarkSFrancis-Security-AesEncryption-Decrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decrypt data using a key. The randomly generated IV must be stored at the beginning of the data, which is done automatically for you by [Encrypt](#M-MarkSFrancis-Security-AesEncryption-Encrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.AesEncryption.Encrypt(System.Byte[],System.Byte[])')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryptedData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to decrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The key to use when decrypting the data |

<a name='M-MarkSFrancis-Security-AesEncryption-Encrypt-System-Byte[],System-Byte[]-'></a>
### Encrypt(data,key) `method` [#](#M-MarkSFrancis-Security-AesEncryption-Encrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Encrypt data using a key. The randomly generated IV is stored at the beginning of the returned data ready to be used when you decrypt the data

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to encrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The key to use when encrypting the data |

<a name='T-MarkSFrancis-Security-Passwords-DuplicateHashVersionException'></a>
## DuplicateHashVersionException [#](#T-MarkSFrancis-Security-Passwords-DuplicateHashVersionException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Passwords

##### Summary

The exception that is thrown when two or more [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion') with the same version number are added to the [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager')

<a name='M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-String-'></a>
### #ctor(message) `constructor` [#](#M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of the [DuplicateHashVersionException](#T-MarkSFrancis-Security-Passwords-DuplicateHashVersionException 'MarkSFrancis.Security.Passwords.DuplicateHashVersionException') with an error message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to diplay |

<a name='M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor(info,context) `constructor` [#](#M-MarkSFrancis-Security-Passwords-DuplicateHashVersionException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initializes a new instance of the [DuplicateHashVersionException](#T-MarkSFrancis-Security-Passwords-DuplicateHashVersionException 'MarkSFrancis.Security.Passwords.DuplicateHashVersionException') class with serialized data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| info | [System.Runtime.Serialization.SerializationInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Serialization.SerializationInfo 'System.Runtime.Serialization.SerializationInfo') | The object that holds the serialized object data |
| context | [System.Runtime.Serialization.StreamingContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Serialization.StreamingContext 'System.Runtime.Serialization.StreamingContext') | The contextual information about the source or destination |

<a name='T-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Extensions

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='T-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions'></a>
## ErrorFactoryExtensions [#](#T-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Passwords.Extensions

##### Summary

Extensions for [ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory')

<a name='M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidHashConfiguration-MarkSFrancis-ErrorFactory,System-Int32,System-Int32,System-Int32-'></a>
### InvalidHashConfiguration(factory,hashLength,hashLengthShouldBe,generatorVersion) `method` [#](#M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidHashConfiguration-MarkSFrancis-ErrorFactory,System-Int32,System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An error to describe that the salt length is invalid

##### Returns

A [TypeLoadException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TypeLoadException 'System.TypeLoadException') asking the user to check the [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion') and the hash

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The factory to extend |
| hashLength | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The length that the hash actually was |
| hashLengthShouldBe | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The length that the hash should've been |
| generatorVersion | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The hash generator version for the [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion') used |

<a name='M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidSaltSize-MarkSFrancis-ErrorFactory,System-Int32,System-Int32-'></a>
### InvalidSaltSize(factory,saltLengthShouldBe,saltLengthWas) `method` [#](#M-MarkSFrancis-Security-Extensions-ErrorFactoryExtensions-InvalidSaltSize-MarkSFrancis-ErrorFactory,System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An error to describe that the salt length is invalid

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The factory to extend |
| saltLengthShouldBe | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The length that the salt should've been |
| saltLengthWas | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The length that the salt actually was |

<a name='M-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions-DuplicateHashVersion-MarkSFrancis-ErrorFactory,System-Int32-'></a>
### DuplicateHashVersion(factory,hashVersion) `method` [#](#M-MarkSFrancis-Security-Passwords-Extensions-ErrorFactoryExtensions-DuplicateHashVersion-MarkSFrancis-ErrorFactory,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create an error describing Duplicate Hash Versions in the [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [MarkSFrancis.ErrorFactory](#T-MarkSFrancis-ErrorFactory 'MarkSFrancis.ErrorFactory') | The factory to use |
| hashVersion | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The hash version for which duplicates have been made |

<a name='T-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption'></a>
## IAsymmetricEncryption [#](#T-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

An asymmetric encryption algorithm where seperate keys are used for encrypting and decrypting. Suitable for sending data to 3rd parties (such as sending messages), but not suited if the same user is encrypting and decrypting the data. Consider using [ISymmetricEncryption](#T-MarkSFrancis-Security-Interfaces-ISymmetricEncryption 'MarkSFrancis.Security.Interfaces.ISymmetricEncryption') if you don't need seperate keys for encrypting and decrypting data

<a name='M-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@-'></a>
### CreateRandomKeys(publicKey,privateKey) `method` [#](#M-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a random pair of keys to use when encrypting (`publicKey`) and decrypting (`privateKey`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| publicKey | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The key to use when encrypting data |
| privateKey | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The key to use when decrypting data |

<a name='T-MarkSFrancis-Security-Interfaces-IEncryption'></a>
## IEncryption [#](#T-MarkSFrancis-Security-Interfaces-IEncryption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

Two way encryption for encrypting and decrypting data using a key

<a name='M-MarkSFrancis-Security-Interfaces-IEncryption-Decrypt-System-Byte[],System-Byte[]-'></a>
### Decrypt(encryptedData,key) `method` [#](#M-MarkSFrancis-Security-Interfaces-IEncryption-Decrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decrypt data using a key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryptedData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to decrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The key to use |

<a name='M-MarkSFrancis-Security-Interfaces-IEncryption-Encrypt-System-Byte[],System-Byte[]-'></a>
### Encrypt(data,key) `method` [#](#M-MarkSFrancis-Security-Interfaces-IEncryption-Encrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Encrypt data using a key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to encrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The key to use |

<a name='T-MarkSFrancis-Security-Extensions-IEncryptionExtensions'></a>
## IEncryptionExtensions [#](#T-MarkSFrancis-Security-Extensions-IEncryptionExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Extensions

##### Summary

Extension for [IEncryption](#T-MarkSFrancis-Security-Interfaces-IEncryption 'MarkSFrancis.Security.Interfaces.IEncryption')

<a name='M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Decrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-Byte[],System-Byte[],System-Text-Encoding-'></a>
### Decrypt(encryption,data,key,encoding) `method` [#](#M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Decrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-Byte[],System-Byte[],System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decrypt text using encoding to transfer between the text and bytes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryption | [MarkSFrancis.Security.Interfaces.IEncryption](#T-MarkSFrancis-Security-Interfaces-IEncryption 'MarkSFrancis.Security.Interfaces.IEncryption') | The encryption algorithm to use |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to decrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The encryption key |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to convert the bytes to text with |

<a name='M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Encrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-String,System-Byte[],System-Text-Encoding-'></a>
### Encrypt(encryption,data,key,encoding) `method` [#](#M-MarkSFrancis-Security-Extensions-IEncryptionExtensions-Encrypt-MarkSFrancis-Security-Interfaces-IEncryption,System-String,System-Byte[],System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Encrypt text using encoding to transfer between the text and bytes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryption | [MarkSFrancis.Security.Interfaces.IEncryption](#T-MarkSFrancis-Security-Interfaces-IEncryption 'MarkSFrancis.Security.Interfaces.IEncryption') | The encryption algorithm to use |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to encrypt |
| key | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The encryption key |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to convert the text to bytes with |

<a name='T-MarkSFrancis-Security-Interfaces-IHash'></a>
## IHash [#](#T-MarkSFrancis-Security-Interfaces-IHash 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

One way hashing

<a name='P-MarkSFrancis-Security-Interfaces-IHash-IterationCount'></a>
### IterationCount `property` [#](#P-MarkSFrancis-Security-Interfaces-IHash-IterationCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of times this hashing algorithm is ran on data

<a name='T-MarkSFrancis-Security-Extensions-IHashExtensions'></a>
## IHashExtensions [#](#T-MarkSFrancis-Security-Extensions-IHashExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Extensions

##### Summary

Extension for [IHashWithSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithSalt 'MarkSFrancis.Security.Interfaces.IHashWithSalt') and [IHashWithoutSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt 'MarkSFrancis.Security.Interfaces.IHashWithoutSalt')

<a name='M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithSalt,System-String,System-Byte[],System-Text-Encoding-'></a>
### Hash(encryption,data,salt,encoding) `method` [#](#M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithSalt,System-String,System-Byte[],System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash text using encoding to transfer between the text and bytes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryption | [MarkSFrancis.Security.Interfaces.IHashWithSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithSalt 'MarkSFrancis.Security.Interfaces.IHashWithSalt') | The hashing algorithm to use |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to hash |
| salt | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The salt to use |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to convert the text to bytes with |

<a name='M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithoutSalt,System-String,System-Text-Encoding-'></a>
### Hash(encryption,data,encoding) `method` [#](#M-MarkSFrancis-Security-Extensions-IHashExtensions-Hash-MarkSFrancis-Security-Interfaces-IHashWithoutSalt,System-String,System-Text-Encoding- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash text using encoding to transfer between the text and bytes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryption | [MarkSFrancis.Security.Interfaces.IHashWithoutSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt 'MarkSFrancis.Security.Interfaces.IHashWithoutSalt') | The hashing algorithm to use |
| data | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to hash |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The encoding to convert the text to bytes with |

<a name='T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt'></a>
## IHashWithoutSalt [#](#T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

One way hashing without a salt. Useful for generating checksums for data at a fixed length

<a name='M-MarkSFrancis-Security-Interfaces-IHashWithoutSalt-Hash-System-Byte[]-'></a>
### Hash(data) `method` [#](#M-MarkSFrancis-Security-Interfaces-IHashWithoutSalt-Hash-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash data

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to hash |

<a name='T-MarkSFrancis-Security-Interfaces-IHashWithSalt'></a>
## IHashWithSalt [#](#T-MarkSFrancis-Security-Interfaces-IHashWithSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

One way hashing using a salt. Useful for storing passwords

<a name='P-MarkSFrancis-Security-Interfaces-IHashWithSalt-SaltBytesLength'></a>
### SaltBytesLength `property` [#](#P-MarkSFrancis-Security-Interfaces-IHashWithSalt-SaltBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the salt used by this hashing algorithm

<a name='M-MarkSFrancis-Security-Interfaces-IHashWithSalt-GenerateSalt'></a>
### GenerateSalt() `method` [#](#M-MarkSFrancis-Security-Interfaces-IHashWithSalt-GenerateSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a random salt with a length appropriate for this hashing algorithm

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Security-Interfaces-IHashWithSalt-Hash-System-Byte[],System-Byte[]-'></a>
### Hash(data,salt) `method` [#](#M-MarkSFrancis-Security-Interfaces-IHashWithSalt-Hash-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash data using a salt

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') |  |
| salt | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') |  |

<a name='T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion'></a>
## IPasswordHashVersion [#](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Passwords.Interface

##### Summary

A Password Hash Version ready for use by the [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager')

<a name='P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-HashBytesLength'></a>
### HashBytesLength `property` [#](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-HashBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the hash produced by this algorithm

<a name='P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-SaltBytesLength'></a>
### SaltBytesLength `property` [#](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-SaltBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the salt needed/ generated by this algorithm

<a name='P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-Version'></a>
### Version `property` [#](#P-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-Version 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The version of this hashing algorithm

<a name='M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateHash-System-Byte[],System-Byte[]-'></a>
### GenerateHash(password,salt) `method` [#](#M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateHash-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a hash using this algorithm

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| password | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The password to hash |
| salt | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The salt to use |

<a name='M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateSalt'></a>
### GenerateSalt() `method` [#](#M-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-GenerateSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a salt for use with this algorithm

##### Returns



##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Security-Interfaces-ISymmetricEncryption'></a>
## ISymmetricEncryption [#](#T-MarkSFrancis-Security-Interfaces-ISymmetricEncryption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Interfaces

##### Summary

A symmetric encryption algorithm. Suitable for password protecting documents, but not suited for storing passwords or sending data to 3rd parties. Consider using [IHashWithSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithSalt 'MarkSFrancis.Security.Interfaces.IHashWithSalt') for storing passwords, or [IAsymmetricEncryption](#T-MarkSFrancis-Security-Interfaces-IAsymmetricEncryption 'MarkSFrancis.Security.Interfaces.IAsymmetricEncryption') for sending data to 3rd parties. If you're using user created password keys instead of random keys, you'll need to hash the passwords to the algorithm's required key length first. Consider using [IHashWithoutSalt](#T-MarkSFrancis-Security-Interfaces-IHashWithoutSalt 'MarkSFrancis.Security.Interfaces.IHashWithoutSalt') for this

<a name='M-MarkSFrancis-Security-Interfaces-ISymmetricEncryption-CreateRandomKey'></a>
### CreateRandomKey() `method` [#](#M-MarkSFrancis-Security-Interfaces-ISymmetricEncryption-CreateRandomKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a random secure key that can be used for this algorithm

##### Returns



##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Security-Passwords-PasswordHashManager'></a>
## PasswordHashManager [#](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Passwords

##### Summary

A central place for managing all your password hashes, including whether they should be updated to the latest algorithm

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion[]-'></a>
### #ctor(hashGenerators) `constructor` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of the [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager') from a collection of [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hashGenerators | [MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion[]](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion[] 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion[]') | The generators to register with the manager |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion}-'></a>
### #ctor(hashGenerators) `constructor` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-#ctor-System-Collections-Generic-IEnumerable{MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of the [PasswordHashManager](#T-MarkSFrancis-Security-Passwords-PasswordHashManager 'MarkSFrancis.Security.Passwords.PasswordHashManager') from a collection of [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hashGenerators | [System.Collections.Generic.IEnumerable{MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion}') | The generators to register with the manager |

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashManager-HashGeneratorServices'></a>
### HashGeneratorServices `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashManager-HashGeneratorServices 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

A collection of all the hash generator services that have been added through [AddHashGenerator](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-AddHashGenerator-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion- 'MarkSFrancis.Security.Passwords.PasswordHashManager.AddHashGenerator(MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion)') or the constructor

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashManager-LatestGenerateHashService'></a>
### LatestGenerateHashService `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashManager-LatestGenerateHashService 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [HashGeneratorServices](#P-MarkSFrancis-Security-Passwords-PasswordHashManager-HashGeneratorServices 'MarkSFrancis.Security.Passwords.PasswordHashManager.HashGeneratorServices') with the highest version number

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-AddHashGenerator-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion-'></a>
### AddHashGenerator(hashGenerator) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-AddHashGenerator-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Add a [IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion') to the service

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hashGenerator | [MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion](#T-MarkSFrancis-Security-Passwords-Interface-IPasswordHashVersion 'MarkSFrancis.Security.Passwords.Interface.IPasswordHashVersion') | The hash generator to add |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-GetHashGeneratorFromHash-System-Byte[]-'></a>
### GetHashGeneratorFromHash(hash) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-GetHashGeneratorFromHash-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the hash generator with a version number that matches the one used by the `hash`

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The hash to get the generator that was used |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashesMatch-System-Byte[],System-Byte[]-'></a>
### HashesMatch(hash1,hash2) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashesMatch-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Checks if the two byte arrays are exactly equal

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash1 | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The first hash to compare |
| hash2 | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The second hash to compare |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashPasswordWithLatestHashGenerator-System-String-'></a>
### HashPasswordWithLatestHashGenerator(password) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-HashPasswordWithLatestHashGenerator-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash a password using the latest hash generator

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The password to hash |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-PasswordMatchesHash-System-String,System-Byte[]-'></a>
### PasswordMatchesHash(password,hash) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-PasswordMatchesHash-System-String,System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether a password matches a hash

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| hash | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') |  |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashManager-ShouldUpdateHash-System-Byte[]-'></a>
### ShouldUpdateHash(hash) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashManager-ShouldUpdateHash-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether a hash is using an old hashing algorithm, and should therefore be updated to the latest algorithm

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The hash to check the version number of |

<a name='T-MarkSFrancis-Security-Passwords-PasswordHashVersionZero'></a>
## PasswordHashVersionZero [#](#T-MarkSFrancis-Security-Passwords-PasswordHashVersionZero 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security.Passwords

##### Summary

A hash generator with a version of zero

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-#ctor'></a>
### #ctor() `constructor` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new instance of [PasswordHashVersionZero](#T-MarkSFrancis-Security-Passwords-PasswordHashVersionZero 'MarkSFrancis.Security.Passwords.PasswordHashVersionZero')

##### Parameters

This constructor has no parameters.

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-HashBytesLength'></a>
### HashBytesLength `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-HashBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the hash produced by this algorithm

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-IterationCount'></a>
### IterationCount `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-IterationCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of times this hash is ran on any passwords

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-SaltBytesLength'></a>
### SaltBytesLength `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-SaltBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the salt needed/ generated by this algorithm

<a name='P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-Version'></a>
### Version `property` [#](#P-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-Version 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The version of this hashing algorithm

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateHash-System-Byte[],System-Byte[]-'></a>
### GenerateHash(password,salt) `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateHash-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a hash from a password and salt

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| password | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The password to hash |
| salt | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The salt to use |

<a name='M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateSalt'></a>
### GenerateSalt() `method` [#](#M-MarkSFrancis-Security-Passwords-PasswordHashVersionZero-GenerateSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a random salt

##### Returns



##### Parameters

This method has no parameters.

<a name='T-MarkSFrancis-Security-Pbkdf2Hash'></a>
## Pbkdf2Hash [#](#T-MarkSFrancis-Security-Pbkdf2Hash 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security

##### Summary

A 1024 bit PBKDF2 hashing algorithm. Suitable for passwords, but generally too slow for checksums. Consider using [Sha256Hash](#T-MarkSFrancis-Security-Sha256Hash 'MarkSFrancis.Security.Sha256Hash') if you're generating checksums

<a name='M-MarkSFrancis-Security-Pbkdf2Hash-#ctor-System-Int32-'></a>
### #ctor(iterationCount) `constructor` [#](#M-MarkSFrancis-Security-Pbkdf2Hash-#ctor-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Pbkdf2Hash](#T-MarkSFrancis-Security-Pbkdf2Hash 'MarkSFrancis.Security.Pbkdf2Hash')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| iterationCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times to run the algorithm when hashing data |

<a name='F-MarkSFrancis-Security-Pbkdf2Hash-HashBytesLength'></a>
### HashBytesLength `constants` [#](#F-MarkSFrancis-Security-Pbkdf2Hash-HashBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the hash generated by the algorithm

<a name='P-MarkSFrancis-Security-Pbkdf2Hash-IterationCount'></a>
### IterationCount `property` [#](#P-MarkSFrancis-Security-Pbkdf2Hash-IterationCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of times the algorithm is ran on data when using [Hash](#M-MarkSFrancis-Security-Pbkdf2Hash-Hash-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.Pbkdf2Hash.Hash(System.Byte[],System.Byte[])')

<a name='P-MarkSFrancis-Security-Pbkdf2Hash-SaltBytesLength'></a>
### SaltBytesLength `property` [#](#P-MarkSFrancis-Security-Pbkdf2Hash-SaltBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of the salt required by the algorithm

<a name='M-MarkSFrancis-Security-Pbkdf2Hash-GenerateSalt'></a>
### GenerateSalt() `method` [#](#M-MarkSFrancis-Security-Pbkdf2Hash-GenerateSalt 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a salt for use with this algorithm

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MarkSFrancis-Security-Pbkdf2Hash-Hash-System-Byte[],System-Byte[]-'></a>
### Hash(data,salt) `method` [#](#M-MarkSFrancis-Security-Pbkdf2Hash-Hash-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash data using a salt

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to hash |
| salt | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The salt to use. This must have the same length as [SaltBytesLength](#P-MarkSFrancis-Security-Pbkdf2Hash-SaltBytesLength 'MarkSFrancis.Security.Pbkdf2Hash.SaltBytesLength') |

<a name='T-MarkSFrancis-Security-RsaEncryption'></a>
## RsaEncryption [#](#T-MarkSFrancis-Security-RsaEncryption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security

##### Summary

A 4096 bit RSA asymmetric encryption algorithm

<a name='F-MarkSFrancis-Security-RsaEncryption-KeyLength'></a>
### KeyLength `constants` [#](#F-MarkSFrancis-Security-RsaEncryption-KeyLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The key size of the RSA Encryption used

<a name='F-MarkSFrancis-Security-RsaEncryption-PrivateKeySize'></a>
### PrivateKeySize `constants` [#](#F-MarkSFrancis-Security-RsaEncryption-PrivateKeySize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The size of the private key that's generated by [CreateRandomKeys](#M-MarkSFrancis-Security-RsaEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'MarkSFrancis.Security.RsaEncryption.CreateRandomKeys(System.Byte[]@,System.Byte[]@)')

<a name='F-MarkSFrancis-Security-RsaEncryption-PublicKeySize'></a>
### PublicKeySize `constants` [#](#F-MarkSFrancis-Security-RsaEncryption-PublicKeySize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The size of the public key that's generated by [CreateRandomKeys](#M-MarkSFrancis-Security-RsaEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'MarkSFrancis.Security.RsaEncryption.CreateRandomKeys(System.Byte[]@,System.Byte[]@)')

<a name='M-MarkSFrancis-Security-RsaEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@-'></a>
### CreateRandomKeys(publicKey,privateKey) `method` [#](#M-MarkSFrancis-Security-RsaEncryption-CreateRandomKeys-System-Byte[]@,System-Byte[]@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create random secure keys for use by [Encrypt](#M-MarkSFrancis-Security-RsaEncryption-Encrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.RsaEncryption.Encrypt(System.Byte[],System.Byte[])') and [Decrypt](#M-MarkSFrancis-Security-RsaEncryption-Decrypt-System-Byte[],System-Byte[]- 'MarkSFrancis.Security.RsaEncryption.Decrypt(System.Byte[],System.Byte[])')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| publicKey | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The generated public key |
| privateKey | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The generated private key |

<a name='M-MarkSFrancis-Security-RsaEncryption-Decrypt-System-Byte[],System-Byte[]-'></a>
### Decrypt(encryptedData,privateKey) `method` [#](#M-MarkSFrancis-Security-RsaEncryption-Decrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decrypt data

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encryptedData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to decrypt |
| privateKey | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The private key to use when decrypting the data |

<a name='M-MarkSFrancis-Security-RsaEncryption-Encrypt-System-Byte[],System-Byte[]-'></a>
### Encrypt(data,publicKey) `method` [#](#M-MarkSFrancis-Security-RsaEncryption-Encrypt-System-Byte[],System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Encrypt data

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to encrypt |
| publicKey | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The public key to use when encrypting the data |

<a name='T-MarkSFrancis-Security-SecureRandomBytes'></a>
## SecureRandomBytes [#](#T-MarkSFrancis-Security-SecureRandomBytes 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security

##### Summary

Provides a way to generate secure random bytes

<a name='M-MarkSFrancis-Security-SecureRandomBytes-Generate-System-Int32-'></a>
### Generate(numberOfBytesToGenerate) `method` [#](#M-MarkSFrancis-Security-SecureRandomBytes-Generate-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generate a number of secure random bytes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| numberOfBytesToGenerate | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to generate |

<a name='T-MarkSFrancis-Security-Sha256Hash'></a>
## Sha256Hash [#](#T-MarkSFrancis-Security-Sha256Hash 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

MarkSFrancis.Security

##### Summary

A 256 bit SHA2 hashing algorithm. Suitable for checksums, but generally not secure for passwords. Consider using [Pbkdf2Hash](#T-MarkSFrancis-Security-Pbkdf2Hash 'MarkSFrancis.Security.Pbkdf2Hash') if you're hashing passwords

<a name='M-MarkSFrancis-Security-Sha256Hash-#ctor-System-Int32-'></a>
### #ctor(iterationCount) `constructor` [#](#M-MarkSFrancis-Security-Sha256Hash-#ctor-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new [Sha256Hash](#T-MarkSFrancis-Security-Sha256Hash 'MarkSFrancis.Security.Sha256Hash')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| iterationCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times to run the algorithm when hashing data |

<a name='F-MarkSFrancis-Security-Sha256Hash-HashBytesLength'></a>
### HashBytesLength `constants` [#](#F-MarkSFrancis-Security-Sha256Hash-HashBytesLength 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of bytes produced when the data is hashed

<a name='P-MarkSFrancis-Security-Sha256Hash-IterationCount'></a>
### IterationCount `property` [#](#P-MarkSFrancis-Security-Sha256Hash-IterationCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of times the algorithm is ran on data when using [Hash](#M-MarkSFrancis-Security-Sha256Hash-Hash-System-Byte[]- 'MarkSFrancis.Security.Sha256Hash.Hash(System.Byte[])')

<a name='M-MarkSFrancis-Security-Sha256Hash-Hash-System-Byte[]-'></a>
### Hash(data) `method` [#](#M-MarkSFrancis-Security-Sha256Hash-Hash-System-Byte[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hash data

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The data to hash |
