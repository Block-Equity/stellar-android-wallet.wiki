Welcome to the stellar-android-wallet wiki!

# Architecture

### Classes and what they do
## LocalStore
LocalStore is your one and only interface with the sharedPreferences on the device. From here you have access to:
* `encryptedPhrase` The RSA encrypted mnemonic. If `isPassphraseUsed` is true, then the passphrase is appended to this mnemonic with a space seperating it.
* `publicKey` Public key for the Stellar account.
* `balances` An array of `AccountResponse.Balance` that either is empty on initialization or filled with the horizon server response.
* `availableBalance` A string of the available balance on the account.
* `isRecoveryPhrase` Boolean that indicates whether account was recovered with a recovery phrase (`true`) or with a secret seed (`false`)
* `showPinOnSend` Boolean that indicates whether to show PIN on sending payment
* `isPassphraseUsed` Boolean that indicates whether a passphrase was used to recover the account in addition to the mnemonic phrase.

## UserSession
## AccountUtils
## NetworkUtils
## StringFormat
## Horizon

### How PinActivity works

#### Refactoring suggestion

### Networking Architecture

### Additional notes
Things to add for app:
* Dependency injection (dagger2)
* Kotlin coroutines instead of Asynctasks
* Retrofit2 as mentioned in networking
