# General

<table>
<tbody>
<tr>
<td><a href="#comparablecollectionbase\`1">ComparableCollectionBase\`1</a></td>
<td><a href="#comparisonrule">ComparisonRule</a></td>
</tr>
<tr>
<td><a href="#icomparablecollection\`1">IComparableCollection\`1</a></td>
<td><a href="#icomparisondata">IComparisonData</a></td>
</tr>
<tr>
<td><a href="#commonserviceprovider">CommonServiceProvider</a></td>
<td><a href="#assemblyasglobalsettingrepository">AssemblyAsGlobalSettingRepository</a></td>
</tr>
<tr>
<td><a href="#badappsettingexception">BadAppSettingException</a></td>
<td><a href="#globalsetting">GlobalSetting</a></td>
</tr>
<tr>
<td><a href="#globalsettingreinitializeexception">GlobalSettingReinitializeException</a></td>
<td><a href="#missingappsettingexception">MissingAppSettingException</a></td>
</tr>
<tr>
<td><a href="#aes">AES</a></td>
<td><a href="#decryptionexception">DecryptionException</a></td>
</tr>
<tr>
<td><a href="#exceptionmessages">ExceptionMessages</a></td>
<td><a href="#arrayextensions">ArrayExtensions</a></td>
</tr>
<tr>
<td><a href="#datasetextensions">DataSetExtensions</a></td>
<td><a href="#datatableextension">DataTableExtension</a></td>
</tr>
<tr>
<td><a href="#datetimeextensions">DateTimeExtensions</a></td>
<td><a href="#ienumerableextensions">IEnumerableExtensions</a></td>
</tr>
<tr>
<td><a href="#objectextensions">ObjectExtensions</a></td>
<td><a href="#stringextensions">StringExtensions</a></td>
</tr>
<tr>
<td><a href="#typeextensions">TypeExtensions</a></td>
<td><a href="#base64helper">Base64Helper</a></td>
</tr>
<tr>
<td><a href="#csvhelper">CsvHelper</a></td>
<td><a href="#enumhelper">EnumHelper</a></td>
</tr>
<tr>
<td><a href="#mailhelper">MailHelper</a></td>
<td><a href="#stringhelper">StringHelper</a></td>
</tr>
<tr>
<td><a href="#xmlhelper">XmlHelper</a></td>
<td><a href="#xmltransformationexception">XmlTransformationException</a></td>
</tr>
<tr>
<td><a href="#logentry">LogEntry</a></td>
<td><a href="#threaddata">ThreadData</a></td>
</tr>
<tr>
<td><a href="#loglevel">LogLevel</a></td>
<td><a href="#logmanager">LogManager</a></td>
</tr>
<tr>
<td><a href="#manager">Manager</a></td>
<td><a href="#memorycachemanager\`1">MemoryCacheManager\`1</a></td>
</tr>
<tr>
<td><a href="#morethanoneobjectfoundexception\`1">MoreThanOneObjectFoundException\`1</a></td>
<td><a href="#objectnotfoundexception\`1">ObjectNotFoundException\`1</a></td>
</tr>
<tr>
<td><a href="#outofrangeexception">OutOfRangeException</a></td>
<td><a href="#servicenotfoundexception">ServiceNotFoundException</a></td>
</tr>
</tbody>
</table>


## ComparableCollectionBase\`1

Encapsulates member for ComparableCollectionBase abstarct class. Inherited classes from this class can represent a collection of T which can be compaired with anothe collection of the same type.

#### Type Parameters

- T - 

### Constructor

Base Initializer.

### Add(item)

Adds a new item of T to the corrent collection.

| Name | Description |
| ---- | ----------- |
| item | *\`0*<br> |

#### Returns

Nothing.

### Add(listOfT)

Adds a new series of T to the corrent collection.

| Name | Description |
| ---- | ----------- |
| listOfT | *System.Collections.Generic.IEnumerable{\`0}*<br> |

#### Returns

Nothing.

### BelongsTo(listOfT)

Indicates if the current collection contains listOfT by using <a href="#comparablecollectionbase\`1.comparisonrule">ComparableCollectionBase\`1.ComparisonRule</a>

| Name | Description |
| ---- | ----------- |
| listOfT | *System.Collections.Generic.IEnumerable{\`0}*<br> |

#### Returns

true/fasle

### Clear

Clears the current collection.

#### Returns

Nothing.

### ComparisonRule

Gets or sets Comparison Rule.

#### Value

Comparison Rule.

### Contains(item)

Indicates if the corrent collection has item.

| Name | Description |
| ---- | ----------- |
| item | *\`0*<br> |

#### Returns

true/false

### CopyTo(array, arrayIndex)

Copies items of the corrent collection to array starting at this index: arrayIndex

| Name | Description |
| ---- | ----------- |
| array | *\`0[]*<br> |
| arrayIndex | *System.Int32*<br> |

#### Returns

Nothing.

### Count

Counts items in the current collection.

### GetEnumerator

Returns an enumerator that iterates through the List<T>.

#### Returns

A List<T>.Enumerator for the List<T>.

### Has(listOfT)

Indicates if the current collection contains listOfT by using <a href="#comparablecollectionbase\`1.comparisonrule">ComparableCollectionBase\`1.ComparisonRule</a>

| Name | Description |
| ---- | ----------- |
| listOfT | *System.Collections.Generic.IEnumerable{\`0}*<br> |

#### Returns

true/false

### IsReadOnly

Indicates if the collection is readonly.

#### Value

Always false!

### Item(System.Int32)

Indexes an object of T in the current collection.

| Name | Description |
| ---- | ----------- |
| index | *Unknown type*<br> |

#### Returns

An item of T.

### Remove(item)

Removes an item from the collection.

| Name | Description |
| ---- | ----------- |
| item | *\`0*<br>The object to remove from the current collection. The value can be null for reference types. |

#### Returns

true if item is successfully removed; otherwise, false. This method also returns false if item was not found in the collection.

### System#Collections#IEnumerable#GetEnumerator

Returns an enumerator that iterates through the List<T>. Implementation for <a href="#system.collections.ienumerable">System.Collections.IEnumerable</a>.

#### Returns

A List<T>.Enumerator for the List<T>.

### X

Gets or set a number which might be used by the associated <a href="#comparablecollectionbase\`1.comparisonrule">ComparableCollectionBase\`1.ComparisonRule</a>.

#### Value

A number which might be used by the associated <a href="#comparablecollectionbase\`1.comparisonrule">ComparableCollectionBase\`1.ComparisonRule</a>.


## ComparisonRule

Specifies different comparison rule for comparing two lists.

### AllOf

First list contains all of the items of the second list.

### AnyOf

First list cotains at list one item that the second list also has it.

### ExactlyTheSame

Lists have exactly the same items.

### ExactlyXof

First list contains exactly X items of the second list. X is defined in <a href="#comparablecollectionbase\`1">ComparableCollectionBase\`1</a>.

### LessThanXof

First list contains less than X items of the second list. X is defined in <a href="#comparablecollectionbase\`1">ComparableCollectionBase\`1</a>.

### MoreThanXof

First list contains more than X items of the second list. X is defined in <a href="#comparablecollectionbase\`1">ComparableCollectionBase\`1</a>.

### NoneOf

Lists have no item in common.


## IComparableCollection\`1

Defines necessary members for an inherited ComparableCollection class.

#### Type Parameters

- T - 

### BelongsTo(listOfT)

Indicates if the current collection contains listOfT by using <a href="#comparisonrule">ComparisonRule</a>

| Name | Description |
| ---- | ----------- |
| listOfT | *System.Collections.Generic.IEnumerable{\`0}*<br> |

#### Returns



### Has(listOfT)

Indicates if the current collection contains listOfT by using <a href="#comparisonrule">ComparisonRule</a>

| Name | Description |
| ---- | ----------- |
| listOfT | *System.Collections.Generic.IEnumerable{\`0}*<br> |

#### Returns



### Item(System.Int32)

Indexes an object of T in the current collection.

| Name | Description |
| ---- | ----------- |
| index | *Unknown type*<br> |

#### Returns




## IComparisonData

Defines necessary members for any inherited class from <a href="#icomparisondata">IComparisonData</a>.

### ComparisonRule

Gets or sets Comparison Rule.

### X

Gets or sets a number which might be used by <a href="#icomparisondata.comparisonrule">IComparisonData.ComparisonRule</a>.


## CommonServiceProvider

Default implementation of <a href="#icommonserviceprovider">ICommonServiceProvider</a> to contain and provide services for the Common Library.

### AddOrReplace\`\`1(services)

Adds or replaces a list of services for a type.

#### Type Parameters

- T - The type that would be asked to be resolved.

| Name | Description |
| ---- | ----------- |
| services | *System.Collections.Generic.IEnumerable{System.Object}*<br>>The response list of objects when code asks for resolving T. |

### AddOrReplace\`\`1(service)

Adds or replaces a service for a type.

#### Type Parameters

- T - The type that would be asked to be resolved.

| Name | Description |
| ---- | ----------- |
| service | *System.Object*<br>The response object when code asks for resolving T. |


## AssemblyAsGlobalSettingRepository

Implementation for <a href="#iglobalsettingrepository">IGlobalSettingRepository</a> to get some of the Globall Settings from an assembly.


## BadAppSettingException

Exception when the value of an appSetting in Web.config (or App.config) cannot be converted to a desired type.

### Constructor(applicationSettingKeyName, appSettingValue, type, innerException)

Initializes a new instance of <a href="#badappsettingexception">BadAppSettingException</a>.

| Name | Description |
| ---- | ----------- |
| applicationSettingKeyName | *System.String*<br> |
| appSettingValue | *System.Object*<br> |
| type | *System.Type*<br> |
| innerException | *System.Exception*<br> |

### ExpectedType

Gets the expected type for the application setting.

### Key

Gets the key for the application setting.

### Value

Gets the value of the application setting.

### General.Configuration.ConfigFileAsGlobalSettingRepository.Get

Gets the value showing if <a href="#globalsetting">GlobalSetting</a>.FriendlyCompanyName is expected as the prefix for appSetting's key.


## GlobalSetting

Encapsulates static properties to prived global application settings.

#### Remarks

For initializing members of this class, call <a href="#globalsetting">GlobalSetting</a>.Initialize() method at the starting point of the application (such as Application_Start() method inside Global.asax.cs file).

### AesKey

Gets AES Key for <a href="#general.cryptography.aes">General.Cryptography.AES</a> Cryptography.

#### Value

AES Key

### ApplicationName

Gets the name of the current running application.

#### Value

The name of the current running application.

### CompanyName

Gets the name of your company.

#### Value

The name of your company.

#### Remarks

CompanyName can be set in 2 ways: 1- Adding "CompanyName" key/value to the {appSettings} section of Web.config or App.config of your application; 2- Setting [assembly: AssemblyCompany("Company Name")] in AssemblyInfo.cs.

### LogLevel

Gets the global log level

#### Value

AES Key

### MemoryCacheAbsoluteExpiration

Gets global number of seconds that for absolute expiration of memory cache.

#### Value

Global number of seconds that for absolute expiration of memory cache.

#### Remarks

Developer can override this value for an specific cache or globalle. <a href="#general.memorycachemanager\`1">General.MemoryCacheManager\`1</a>

### Recaptcha2Enable

Gets Google Recaptcha base URL.

#### Value

Google Recaptcha base URL

### Recaptcha2PrivateKey

Gets Google Recaptcha Private Key.

#### Value

Google Recaptcha Private Key

### Recaptcha2PublicKey

Gets Google Recaptcha Public Key.

#### Value

Google Recaptcha Public Key

### Recaptcha2Url

Gets Google Recaptcha base URL.

#### Value

Google Recaptcha base URL

### Version

Gets version of the current application.

#### Value

The version of the current application.

### VersionString

Gets version of the current application in string.

#### Value

The version of the current application in string.


## GlobalSettingReinitializeException

Exception if <a href="#globalsettingbase">GlobalSettingBase</a>.Initialize() method call for the second time.


## MissingAppSettingException

Exception for a missing appSetting.

### Constructor(missingElement, key)

Constructor of MissingAppSettingException.

| Name | Description |
| ---- | ----------- |
| missingElement | *System.String*<br>Title of the missing element. E.g. "Application Name". |
| key | *System.String*<br>key that is missing from Web.config or App.config. |


## AES

Encapsulates members to faciliates AES encryption and decryption.

### Constructor(key)

Creates a new instance of <a href="#aes">AES</a>

| Name | Description |
| ---- | ----------- |
| key | *System.Byte[]*<br>AES key |

### Decrypt(cipherBytes, vector)

Decrypts cipherBytes by using <a href="#aes.key">AES.Key</a> and vector.

| Name | Description |
| ---- | ----------- |
| cipherBytes | *System.Byte[]*<br>Encrypted data in byte array. |
| vector | *System.Byte[]*<br>AES vector(IV) in byte array. |

#### Returns

Plain text.

### Decrypt(cipherText, splitter)

Decrypts cipherText to plain text. The method assumes that cipherText is in this format: {vector string}{splitter char}{cipherText} Sample: 193017219101214006208145014084217162137012222209:949389489834798704520978127843987470834087943609430879843790843

| Name | Description |
| ---- | ----------- |
| cipherText | *System.String*<br>Encrypted text. |
| splitter | *System.Char*<br>Separator character. |

#### Returns

Plain text.

### Decrypt(cipherText, vector)

Decrypts cipherText.

| Name | Description |
| ---- | ----------- |
| cipherText | *System.String*<br>Encrypted text. |
| vector | *System.String*<br>AES vector(IV). |

#### Returns

Plain text.

### DEFAULT_IV_SPLITTER

Gets default AES vector splitter.

#### Value

AES vector splitter.

### Encrypt(plainText, vector)

Encrypts plainText and returns an encrypted byte array.

| Name | Description |
| ---- | ----------- |
| plainText | *System.String*<br>Text to be encrypted. |
| vector | *System.Byte[]@*<br>The generated IV which is used to encrypt plainText and generate the result. |

#### Returns

Encrypted byte array.

### EncryptToString(plainText, vector)

Encrypts plainText and returns a string suitable for passing in a URL.

| Name | Description |
| ---- | ----------- |
| plainText | *System.String*<br>Text to be encrypted. |
| vector | *System.Byte[]@*<br>Generated AES vector. |

#### Returns

Encrypted text.

### EncryptToString(plainText, splitter)

Encrypts plainText and adds vector(IV) at the beginnig of result, using splitter as the separator.

| Name | Description |
| ---- | ----------- |
| plainText | *System.String*<br>Text to be encrypted. |
| splitter | *System.Char*<br>The character that separate encrypted text and vector(IV). |

#### Returns

Encrypted text.

### EncryptToString(plainText, vector)

Encrypts plainText and returns a string suitable for passing in a URL.

| Name | Description |
| ---- | ----------- |
| plainText | *System.String*<br>Text to be encrypted. |
| vector | *System.String@*<br>Generated AES vector. |

#### Returns

Encrypted text.

### Key

Gets or sets a key for AES.

#### Value

Key for AES.

### TryDecrypt(cipherText, plainText, splitter)

Tries to decrypt cipherText. The method assumes that cipherText is in this format: {vector string}{splitter char}{cipherText} Sample: 193017219101214006208145014084217162137012222209:949389489834798704520978127843987470834087943609430879843790843

| Name | Description |
| ---- | ----------- |
| cipherText | *System.String*<br>Encrypted text. |
| plainText | *System.String@*<br>Plain text result of decryption. |
| splitter | *System.Char*<br>Separator character. |

#### Returns

True if succeed; otherwise, false.

### ValidateKey(key)

Validates AES key.

| Name | Description |
| ---- | ----------- |
| key | *System.Byte[]*<br>AES key. |


## DecryptionException

Decryption Exception.

### Constructor(cipherBytes, vector, innerException)

Initializes a new instance of <a href="#decryptionexception">DecryptionException</a>.

| Name | Description |
| ---- | ----------- |
| cipherBytes | *System.Byte[]*<br> |
| vector | *System.Byte[]*<br> |
| innerException | *System.Exception*<br> |

### BuildErrorMessage(cipherBytes, vector)

Builds the error message.

| Name | Description |
| ---- | ----------- |
| cipherBytes | *System.Byte[]*<br> |
| vector | *System.Byte[]*<br> |

#### Returns

Error message


## ExceptionMessages

A strongly-typed resource class, for looking up localized strings, etc.

### BadAppSettingException

Looks up a localized string similar to The value of appSetting '{0}' is '{1}' which cannot be converted to the type '{2}'..

### CompanyNameMissingException

Looks up a localized string similar to Company Name cannot be found. Either add the company name to the [assembly: AssemblyCompany("")] attribute of AssemblyInfo.cs or add a new item to the <appSettings> node of Web.config (or App.config) with this key: "{0}"..

### Culture

Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class.

### EmptyCollectionException

Looks up a localized string similar to EmptyCollectionException.

### GlobalSettingReinitializeException

Looks up a localized string similar to GlobalSetting cannot be re-initialized. Call <see cref="GlobalSetting"/>.Initialize() method only one time at the starting point of the application (E.g. Application_Start() method inside Global.asax.cs file)..

### MissingAppSettingException

Looks up a localized string similar to "{0}" is not defined in the Application Setting collection. Add "{1}" to <appSettings> node of the application Web.config or App.config..

### MoreThanOneObjectFoundException

Looks up a localized string similar to MoreThanOneObjectFoundException.

### NotRightTypeValidationError

Looks up a localized string similar to Not a right type..

### ObjectNotFoundException

Looks up a localized string similar to ObjectNotFoundException.

### OutOfRangeException

Looks up a localized string similar to OutOfRangeException.

### ResourceManager

Returns the cached ResourceManager instance used by this class.

### XmlTransformationException

Looks up a localized string similar to XmlTransformationException.


## ArrayExtensions

Encapsulates extentions methods for <a href="#system.array">System.Array</a> class.

### ToArray\`\`1(array)

Converts this array to T.

#### Type Parameters

- T - Type of arrya.

| Name | Description |
| ---- | ----------- |
| array | *System.Array*<br> |

#### Returns

Array.

### ToArrayOf\`\`1(array)

Converts this array to array of T.

#### Type Parameters

- T - Type of arrya.

| Name | Description |
| ---- | ----------- |
| array | *System.Array*<br> |

#### Returns

Array of type T


## DataSetExtensions

Contains extension methods for the <a href="#system.data.dataset">System.Data.DataSet</a> type.

### GetXmlIncludingNull(thisDataSet)

Gets XML string of this <a href="#system.data.dataset">System.Data.DataSet</a> including cells with `null` value in the first row.

| Name | Description |
| ---- | ----------- |
| thisDataSet | *System.Data.DataSet*<br>Current DataSet. |

#### Returns

A XML string including cells with `null` value in the first row.


## DataTableExtension

Contains extension methods to work on entities.

### ConvertRowsToList\`\`1(dataTable, conversion)

Converts all <a href="#system.data.datatable.rows">System.Data.DataTable.Rows</a> of a <a href="#system.data.datatable">System.Data.DataTable</a> to a List of T.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| dataTable | *System.Data.DataTable*<br> |
| conversion | *System.Converter{System.Data.DataRow,\`\`0}*<br> |

#### Returns

A list of T.


## DateTimeExtensions

An static class to contain DateTime extension methods.


## IEnumerableExtensions



### BelongsTo\`\`1(thisListOfT, comparingRule, listOfT, X)



#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| thisListOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| comparingRule | *General.Collections.ComparisonRule*<br> |
| listOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| X | *System.Int32*<br> |

#### Returns



### CounEqualItems\`\`1(thisListOfT, listOfT)



#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| thisListOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| listOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |

#### Returns



### ForEach\`\`1(source, action)

Executes an action on each of source's items.

#### Type Parameters

- T - Type

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{\`\`0}*<br>Any IEnumerable{T}. |
| action | *System.Action{\`\`0}*<br>An action to be executed on each item of source. |

### Has\`\`1(thisListOfT, comparingRule, listOfT, X)



#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| thisListOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| comparingRule | *General.Collections.ComparisonRule*<br> |
| listOfT | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| X | *System.Int32*<br> |

#### Returns




## ObjectExtensions

Encapsulates extentions methods for <a href="#system.object">System.Object</a> class.

### To\`\`1(obj)

An extension method to convert this <a href="#system.object">System.Object</a> to an instance of T.

#### Type Parameters

- T - The type to convert to.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>This object. |

#### Returns

An instance of T.


## StringExtensions

An static class to contain String extension methods.

### AllIndexesOf(str, value)

Returns a list of all positions of value inside this string str.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>This string. |
| value | *System.String*<br>A string. |

#### Returns

List of all positions of value inside this string str.

### ToValidFileName(str)

Returns a valid file name string of this string. It doesn't change the current string value.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>This string. |

#### Returns

A valid file name string.

### TrimSpacesAndDoubleQuotes(str)

Removes all leading and trailing white-space characters from the str.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>A string. |

#### Returns

Cleaned up string.


## TypeExtensions

Encapsulates extentions methods for <a href="#system.type">System.Type</a> class.

### GetEnumerableType(type)

Returns the Type of T, if type is of type <a href="#system.collections.generic.ienumerable\`1">System.Collections.Generic.IEnumerable\`1</a>; otherwise, returns null.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Any type that inherits from <a href="#system.collections.generic.ienumerable\`1">System.Collections.Generic.IEnumerable\`1</a> inteface. |

#### Returns

The Type of T, if type is of type <a href="#system.collections.generic.ienumerable\`1">System.Collections.Generic.IEnumerable\`1</a>; otherwise, returns null.

#### Remarks

Got it from: http://stackoverflow.com/a/1846690/538387

### General.Helpers.AppSettingsHelper.Get\`\`1(appSettingKey, defaultValue)

Returns the value of an appSetting (appSettingKey) if it exist; if not, returns defaultValue

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| appSettingKey | *System.String*<br>Key of appSetting |
| defaultValue | *System.Object*<br>value to return if appSettingKey does not exist in application settings collection. |

#### Returns

The value of an appSetting if it exist; if not, returns defaultValue.

### General.Helpers.AppSettingsHelper.Get\`\`1(appSettingKey)

Returns the value of an appSetting (appSettingKey).

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| appSettingKey | *System.String*<br> |

#### Returns



*General.Configuration.MissingAppSettingException:* thrown if appSettingKey cannot be found in the Web.config (or App.config).


## Base64Helper

An static class to facilitate encoding/decoding to/from Base64.

### DecodeFromBase64(encodedData, encoding)

Returns a dencoded string from encodedData using encoding text encoding.

| Name | Description |
| ---- | ----------- |
| encodedData | *System.String*<br>A base 64 encoded string. |
| encoding | *System.Text.Encoding*<br>A <a href="#system.text.encoding">System.Text.Encoding</a>class to do the encoding. |

#### Returns

A string which is decoded from encodedData.

### DecodeFromBase64(encodedData)

Returns a dencoded string from encodedData using default text encoding (<a href="#system.text.encoding.default">System.Text.Encoding.Default</a>).

| Name | Description |
| ---- | ----------- |
| encodedData | *System.String*<br>A base 64 encoded string. |

#### Returns

A string which is decoded from encodedData.

### DecodeFromBase64UrlSafe(str)

Decode Base64 encoded string with URL and Filename Safe Alphabet using UTF-8.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>Base64 code |

#### Returns

The decoded string.

### EncodeToBase64(username, password, encoding)

Returns a Base64 encoded string of username and password using encoding text encoding. Return value is usually used for Authorization field of HTTP request header.

| Name | Description |
| ---- | ----------- |
| username | *System.String*<br> |
| password | *System.String*<br> |
| encoding | *System.Text.Encoding*<br>A <a href="#system.text.encoding">System.Text.Encoding</a>class to do the encoding. |

#### Returns

A base64 encoded string.

### EncodeToBase64(username, password)

Returns a Base64 encoded string of username and password using default text encoding (<a href="#system.text.encoding.default">System.Text.Encoding.Default</a>).

| Name | Description |
| ---- | ----------- |
| username | *System.String*<br> |
| password | *System.String*<br> |

#### Remarks

Return value is usually used for Authorization field of HTTP request header.

#### Returns

A base64 encoded string.

### EncodeToBase64(toEncode, encoding)

Returns a Base64 encoded string from toEncode using encoding text encoding.

| Name | Description |
| ---- | ----------- |
| toEncode | *System.String*<br>A string for encoding. |
| encoding | *System.Text.Encoding*<br>A <a href="#system.text.encoding">System.Text.Encoding</a>class to do the encoding. |

#### Returns

A base64 encoded string.

### EncodeToBase64(toEncode)

Returns a Base64 encoded string from toEncode using default text encoding (<a href="#system.text.encoding.default">System.Text.Encoding.Default</a>).

| Name | Description |
| ---- | ----------- |
| toEncode | *System.String*<br>A string for encoding. |

#### Returns

A base64 encoded string.

### EncodeToBase64UrlSafe(encBuff)

Base 64 Encoding with URL and Filename Safe Alphabet using UTF-8 character set.

| Name | Description |
| ---- | ----------- |
| encBuff | *System.Byte[]*<br>The origianl array of byte. |

#### Returns

The Base64 encoded string

### ExtractUsernamePasswordFromBase64(encodedData, username, password)

Extracts username and password from a base64 encoded string using default text encoding (<a href="#system.text.encoding.default">System.Text.Encoding.Default</a>).

| Name | Description |
| ---- | ----------- |
| encodedData | *System.String*<br>A base 64 encoded string. |
| username | *System.String@*<br> |
| password | *System.String@*<br> |

#### Remarks

If HttpRequestHeaders.Authorization.Parameter is passed as encodedData, decoded username and password would be sent out in username and password respectively.

### ExtractUsernamePasswordFromBase64(encodedData, encoding, username, password)

Extracts username and password from a base64 encoded string using encoding text encoding.

| Name | Description |
| ---- | ----------- |
| encodedData | *System.String*<br>A base 64 encoded string. |
| encoding | *System.Text.Encoding*<br>A <a href="#system.text.encoding">System.Text.Encoding</a>class to do the encoding. |
| username | *System.String@*<br> |
| password | *System.String@*<br> |

#### Remarks

If HttpRequestHeaders.Authorization.Parameter is passed as encodedData, decoded username and password would be sent out in username and password respectively.


## CsvHelper

Encapsulates functions in a static class to work with comma-separated values (CSV).

### ReadAll(csvText)

Reads all the lines of a CSV string and reaturns all of data in a list of string array.

| Name | Description |
| ---- | ----------- |
| csvText | *System.String*<br>A string cotains comma-separated values (CSV), one line or multi lines. |

#### Returns

List of arrays of string.

### ReadLine(csvLine)

Reads a line of a comma-separated values (CSV) and an array of string, each item holds a value, respectively.

| Name | Description |
| ---- | ----------- |
| csvLine | *System.String*<br> |

#### Returns

Arry of string.


## EnumHelper

Contains static Enum helper methods.

### Parse\`\`1(value)

Converts passed value (either string or integer) to a value of type TEnum. TEnum must be an enumerator. value can be: - A string value equal to one of the TEnum's item (e.g. "Sunday" or "sUndAy" while TEnum is <a href="#system.dayofweek">System.DayOfWeek</a>, returns DayOfWeek.Sunday). - An integer value equal to one of the TEnum's item (e.g. 0 while TEnum is <a href="#system.dayofweek">System.DayOfWeek</a>, returns DayOfWeek.Sunday). - A comma separated string value, if TEnum is decorated by <a href="#system.flagsattribute">System.FlagsAttribute</a> (e.g. "None, RemoveEmptyEntries" or "noNE,removeemptyentries" while TEnum is <a href="#system.stringsplitoptions">System.StringSplitOptions</a>, returns StringSplitOptions.None|StringSplitOptions.RemoveEmptyEntries)

#### Type Parameters

- TEnum - An enum type.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br>A string or integer value which has to convert to one of TEnum's item. |

#### Returns

Equivalent TEnum item for value.

### TryParse(System.Object,System.Type)

Tries to parse value to a valid member of enum enumType.

#### Returns

A valid member of enum enumType.

### TryParse\`\`1(value, defaultValue)

Tries to convert passed value (either string or integer) to a value of type TEnum. If the try fails, it returens given defaultValue. TEnum must be an enumerator. value can be: - A string value equal to one of the TEnum's item (e.g. "Sunday" or "sUndAy" while TEnum is <a href="#system.dayofweek">System.DayOfWeek</a>, returns DayOfWeek.Sunday). - An integer value equal to one of the TEnum's item (e.g. 0 while TEnum is <a href="#system.dayofweek">System.DayOfWeek</a>, returns DayOfWeek.Sunday). - A comma separated string value, if TEnum is decorated by <a href="#system.flagsattribute">System.FlagsAttribute</a> (e.g. "None, RemoveEmptyEntries" or "noNE,removeemptyentries" while TEnum is <a href="#system.stringsplitoptions">System.StringSplitOptions</a>, returns StringSplitOptions.None|StringSplitOptions.RemoveEmptyEntries)

#### Type Parameters

- TEnum - An enum type.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br>A string or integer value which has to convert to one of TEnum's item. |
| defaultValue | *\`\`0*<br>The default value. |

#### Returns

Equivalent TEnum item for value.


## MailHelper

Encapsulates helpful functions for working with e-mails.

### Send(message)

Sends an e-mail.

| Name | Description |
| ---- | ----------- |
| message | *System.Net.Mail.MailMessage*<br> |

### SendEmail(toAddress, subject, messageBody)

Sends an e-mail.

| Name | Description |
| ---- | ----------- |
| toAddress | *System.String*<br> |
| subject | *System.String*<br> |
| messageBody | *System.String*<br> |


## StringHelper

Encapsulates extention methods for <a href="#system.string">System.String</a> type.

### ByteArrayToString(byteArr)

Converts a byte array to a string. 
#### See also

- <a href="#stringhelper.stringtobytearray(system.string,system.char)">StringHelper.StringToByteArray(System.String,System.Char)</a>
 Same comment as StrToByteArray(string). Normally the conversion would use an ASCII encoding in the other direction: System.Text.ASCIIEncoding enc = new System.Text.ASCIIEncoding(); return enc.GetString(byteArr);

| Name | Description |
| ---- | ----------- |
| byteArr | *System.Byte[]*<br>An array of bytes. |

#### Returns

string

### SplitInParts(str, partLength)



| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| partLength | *System.Int32*<br> |

#### Returns



### StringToByteArray(str, splitter)



| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| splitter | *System.Char*<br> |

#### Returns




## XmlHelper

Encapsulates functions for helping work with XML data.

### Transform(System.String,System.String)

Transforms and returns an XML (xmlString) by using an XSLT file from xsltPath.

#### Returns

Transformed XML string.

#### Remarks

For more information about XML Transformation, read: - http://www.w3.org/TR/xslt - http://www.w3schools.com/xsl - http://msdn.microsoft.com/en-us/library/ms256069(v=vs.100).aspx - http://forums.asp.net/t/1256636.aspx?Generating+HTML+Reports+in+C+with+XML+Data+


## XmlTransformationException

Xml Transformation Exception.

### Constructor(xmlString, xsltPath, innerException)

Initializes a new instance of <a href="#xmltransformationexception">XmlTransformationException</a>

| Name | Description |
| ---- | ----------- |
| xmlString | *System.String*<br>XML in string format. |
| xsltPath | *System.String*<br>Physical path to XSLT file. |
| innerException | *System.Exception*<br>Inner exception, is exists. |

### BuildErrorMessage(xmlString, xsltPath)

Builds and returns exception message for an <a href="#xmltransformationexception">XmlTransformationException</a> instance.

| Name | Description |
| ---- | ----------- |
| xmlString | *System.String*<br>XML in string format. |
| xsltPath | *System.String*<br>Physical path to XSLT file. |

#### Returns

Exception message for an <a href="#xmltransformationexception">XmlTransformationException</a> instance.

### General.ICommonServiceProvider.GetService\`\`1

Gets the service object of the specified type.

#### Type Parameters

- T - The type of service object to get.

#### Returns

A service object of T.

### General.ICommonServiceProvider.GetServices(serviceType)

Gets the list of service objects of the specified type.

| Name | Description |
| ---- | ----------- |
| serviceType | *System.Type*<br>An object that specifies the type of service object to get. |

#### Returns

A list of service object of type serviceType.

### General.ICommonServiceProvider.GetServices\`\`1

Gets the list of service objects of the specified type.

#### Type Parameters

- T - The type of service object to get.

#### Returns

A list of service objects of T.

### General.LogManagement.CommonLogger.AutomaticallyDisabled

Gets if Log Manager is automatically disabled.

#### Value

True if automatically disabled, otherwise false.

### General.LogManagement.CommonLogger.SaveLog(logEntry)

Save log to the target logging repository.

| Name | Description |
| ---- | ----------- |
| logEntry | *General.LogManagement.LogEntry*<br> |

### General.LogManagement.CommonLogger.SkipLoggin(logLevel)

Returns if it should skip Logging.

| Name | Description |
| ---- | ----------- |
| logLevel | *General.LogManagement.LogLevel*<br> |

#### Returns

True if should skip logging, otherwise false

### General.LogManagement.ICommonLogger.Log(logLevel, exception, message, methodName, className, stackFrameIndex)

Logs an event to the log repository.

| Name | Description |
| ---- | ----------- |
| logLevel | *General.LogManagement.LogLevel*<br> |
| exception | *System.Exception*<br> |
| message | *System.String*<br> |
| methodName | *System.String*<br> |
| className | *System.String*<br> |
| stackFrameIndex | *System.Int32*<br> |


## LogEntry

Encapsoluate a log entry members.

### Constructor

Default constructor of class.

### ApplicationName

Gets or sets Application name, from there this log entry was created.

### ApplicationVersion

Gets or sets version of the application/assembly.

### ClassName

Gets or sets Class name, from there this log entry was created.

### Date

Gets or sets the date the log is created.

### Exception

Gets or sets ExceptionData, if an exception causes this log.

### Level

Severity level of the log.

### LogID

Gets Unique ID of the logEntry

### MachineName

Gets or sets name of the coputer or server.

### Message

Gets or sets text message of the log.

### MethodName

Gets or sets Method name, from there this log entry was created.

### ProcessID

Gets or sets Process ID.

### StackFrame

Gets or sets Stack Frame.

### StackTrace

Gets or sets the Stack Trace.

### Thread

Gets or sets ThreadData, containing part of Thread data when this log was created.


## ThreadData

Encapsulates some of a Thread data.

### Constructor

Constructor of class.

### CurrentCulture

Gets or sets the culture of the Thread that this ThreadData is created based on.

### CurrentUICulture

Gets or sets UI Culture of the Thread that this ThreadData is created based on.

### Equals(obj)



| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br> |

#### Returns



### ManagedThreadId

Gets or sets Thread ID of the Thread that this ThreadData is created based on.

### Priority

Gets or sets Priority of the Thread that this ThreadData is created based on.

### ThreadName

Gets or sets Thread Name of the Thread that this ThreadData is created based on.

### ThreadState

Gets or sets state of the Thread that this ThreadData is created based on.

### General.LogManagement.LogEntry.ThreadIdentity

Gets or sets Thread Identity.

### General.LogManagement.LogEntry.ToString

Returns a string that represents the current instance of <a href="#general.logmanagement.logentry">General.LogManagement.LogEntry</a>.

#### Returns

A string that represents the current object.

### General.LogManagement.LogEntry.WindowsIdentity

Gets or sets Windows Identity.


## LogLevel

Level of a log entry.

### Debug

Debugg Level Logging

### Error

Page counter enumerator

### Fatal

Fatal Level Logging

### Info

Error Level Logging

### Trace

Service Level Logging

### Warning

Warning Level Logging


## LogManager

Encapsulates functionalities for logging.

### _appName

The Application Name to be used for logging messages

### _isInitialized

Is LogManager ever Initialized?

### AutomaticallyDisabled

Gets if Log Manager is automatically disabled.

#### Value

True if automatically disabled, otherwise false.

### Initialize(loggingProxy)

Initializes the LogManager.

| Name | Description |
| ---- | ----------- |
| loggingProxy | *General.LogManagement.ILoggingProxy*<br>a logProxy object. |

#### Returns

True if succesfully initialized, otherwise false.

### Initialize(applicationName, applicationVersion, loggingProxies)

Initializes the LogManager.

| Name | Description |
| ---- | ----------- |
| applicationName | *System.String*<br>Name of current application. |
| applicationVersion | *System.String*<br>Version of current application. |
| loggingProxies | *System.Collections.Generic.IEnumerable{General.LogManagement.ILoggingProxy}*<br>a list of logProxy objects. |

#### Returns

True if succesfully initialized, otherwise false.

### IsInitialized

Gets if LogManager has already initialized.

### Log(logLevel, exception, message, methodName, className, stackFrameIndex)

Logs an event to the log repository.

| Name | Description |
| ---- | ----------- |
| logLevel | *General.LogManagement.LogLevel*<br> |
| exception | *System.Exception*<br> |
| message | *System.String*<br> |
| methodName | *System.String*<br> |
| className | *System.String*<br> |
| stackFrameIndex | *System.Int32*<br> |

### SaveLog(logEntry)

Save log to the target logging repository.

| Name | Description |
| ---- | ----------- |
| logEntry | *General.LogManagement.LogEntry*<br> |

### SkipLoggin(logLevel)

Returns if it should skip Logging.

| Name | Description |
| ---- | ----------- |
| logLevel | *General.LogManagement.LogLevel*<br> |

#### Returns

True if should skip logging, otherwise false


## Manager

A singleton implementation to encapsulate necessary elements for the Common Library.

### GlobalSetting

Gets a container of global settings by calling <a href="#manager">Manager</a>.Instance.ServiceProveder.Get().

#### Value

A container of global settings.

#### Remarks

Becareful if you want to set or make changes to this property. Many other classes and functions in the Common Library use this property to get an initialized instance of <a href="#manager.globalsetting">Manager.GlobalSetting</a>.

### Instance

Gets the single and the only instance of the <a href="#manager">Manager</a>.

### ServiceProvider

Gets or sets a Service Provider for the Common library.

#### Value

A Service Provider for the Common library.

#### Remarks

Becareful if you want to set or make changes to this property. Many other classes and functions in the Common Library use this property to get the Service Provider.


## MemoryCacheManager\`1

Encapsulates generic methods to implement in memory caching.

#### Type Parameters

- T - 

#### Remarks

To implement a customized cache for a specific entity, create a derived class from this class. For instance: 
```

                 public sealed class MyEntityMemoryCacheManager : MemoryCacheManager{MyEntity}
                 {
                     public static void Set(MyEntity entity, CacheItemPolicy policy)
                     {
                         // implementation
                         // generate the key based on the entity
                     }
            
                     public static void Get(long entityID, string revision) // Or any other parameters that make sense for MyEntity to recreate the "cache key"
                     {
                         // implementation
                         // get the entity based on the parameters
                     }
                 }
             
```


### DefaultGlobalAbsoluteExpiration

Gets or sets default global absolute expiration.

#### Remarks

If no policy pass to the GenericSet() methos, and the value of this field is not zero, a new <a href="#system.runtime.caching.cacheitempolicy">System.Runtime.Caching.CacheItemPolicy</a> with AbsoluteExpiration equals to the value of this field will be assign to the cached entity.

### GenericGet(keys)

Gets chahed value for keys, if there's any in the memory cache.

| Name | Description |
| ---- | ----------- |
| keys | *System.Object[]*<br>Values to be used for creating a unique cache key. |

#### Returns

Chahed value, if there's any; otherwise, null.

### GenericSet(entity, policy, keys)

Saves entity in the memory cache.

| Name | Description |
| ---- | ----------- |
| entity | *\`0*<br>An instance of any entity to be cached in memory. |
| policy | *System.Runtime.Caching.CacheItemPolicy*<br>Cache policy |
| keys | *System.Object[]*<br>Values to be used for creating a unique cache key. |


## MoreThanOneObjectFoundException\`1



#### Type Parameters

- T - 

### Constructor(propertyName, value)



| Name | Description |
| ---- | ----------- |
| propertyName | *System.String*<br> |
| value | *System.Object*<br> |


## ObjectNotFoundException\`1

Exception when the app cannot find an specific object.

#### Type Parameters

- T - Type of an entity.

### Constructor(idOrName)

Initialize an instance of <a href="#objectnotfoundexception\`1">ObjectNotFoundException\`1</a>.

| Name | Description |
| ---- | ----------- |
| idOrName | *System.Object*<br>ID or name of the instance of T that cannot be found. |

### IdOrName

ID or name of the instance of T that cannot be found.


## OutOfRangeException

The exception that is thrown when the value of an argument is outside the allowable range of values. This is an extension of <a href="#system.argumentoutofrangeexception">System.ArgumentOutOfRangeException</a>.

### Constructor(paramName, actualValue, validValues, message)

Initializes a new instance of <a href="#outofrangeexception">OutOfRangeException</a>.

| Name | Description |
| ---- | ----------- |
| paramName | *System.String*<br>The name of the parameter that caused the exception. |
| actualValue | *System.Object*<br>The value of the argument that causes this exception. |
| validValues | *System.String*<br>The valid values for paramName. |
| message | *System.String*<br>The message that describes the error. |

### ValidValues

Gets valid values for the parameters which this <a href="#outofrangeexception">OutOfRangeException</a> has been raised for.


## ServiceNotFoundException

Defines an exception thrown when there is no service for the requested type.

### Constructor(type)

Initializes a new <a href="#servicenotfoundexception">ServiceNotFoundException</a>.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br> |

### ServiceType

The type that there is no service available for it.
