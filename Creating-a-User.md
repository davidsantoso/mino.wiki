## Creating a User 

For example, a Javascript client would send this as the POST request body to the Users controller.

```js
{
    data: "cdVQSa6X5hwLMA006r0e9AqgxIae4XcB3os7UreMW6DutBNpAzvNtYPTTEasvfFmXutvdIMhP2pqiRTdZYKQu7qsTDRV8FF9RQYp9StDoxDDIaPIb3JS0EsZ9IMPpdtOaqnxBLV0K/W9jsa1GGhBlOUO5wsgWALqHt5
G65EaBN8+Ef5/Qe6VtNijdagYF++OMRlpSwvWRqYZ89FSG1i4b5feHTjLruGc2gLHOohQ1sIylNCukIC77kWfYNZzOSWxso1HatSHoieYrJjeu+iaaGmdzgjLpPE1WRDGOJ3Ycaa1wcErCePdtWF8jcxP5x5iCQ5U0jLHndf0HvZl8TC1f
4759KSMhDraVdWS/9YKq/xoTuYDoEnhytmncgnEcB0yFnbySY+wnWSp4STilTur0ns=",
    public_key: "Nak2khxef7Qn6HKemaj38T2/1x38AcIUAFPWLQtVby0=",
    nonce: "bb0U33NFHg4QqlwtLL9oQY365ajvL4bv"
}
```

Everything under the `data` key is what you actually want to send/normally send to the create action of the Users controller, but it has been encrypted. If it weren't encrypted, it would look like this-

```js
{
    data: {
        email: "daryl.dixon@mail.com",
        public_key: "Nak2khxef7Qn6HKemaj38T2/1x38AcIUAFPWLQtVby0=",
        encrypted_private_key: "yybVgE+zUyH6CkdnA8Jozbx13OsKmphyFlVTjxkSky7W2aYKx52RRXNs2PKOVztF"
        nonce: "bb0U33NFHg4QqlwtLL9oQY365ajvL4bv",
        salt: "AEoZJXoc6g7Tw1b3p1QtaNMFlFqqh12sZdBFGjXKx7c="
    },
    public_key: "Nak2khxef7Qn6HKemaj38T2/1x38AcIUAFPWLQtVby0=",
    nonce: "bb0U33NFHg4QqlwtLL9oQY365ajvL4bv"
}
```

Before each controller action, `decrypt_request_data` is called to decrypt the `data` attribute, then the `data` hash is passed along to the appropriate controller action. Since from a controller action standpoint nothing has really changed, the controller will still take care of enforcing things like strong params, etc. There just a single decrypt preprocessing step before each action.

See [lines 23-32](https://github.com/davidsantoso/mino/blob/master/app/controllers/application_controller.rb#L23-32) of the application controller.

Why pass the `public_key` and `nonce` twice? Well, this is the only controller action that will actually have it in the `data` hash since it relates to creating a user. All other controller actions will not have them in the `data` hash so it seemed a bit silly to try and figure out a way to not include them twice for a single action that only happens for a user once.

## Example User Create Request Body Build

For a Javascript client using the [libsodium and libsodium-wrappers](https://github.com/jedisct1/libsodium.js) libraries.

### 1. First, generate your keys, a nonce, and salt.

```js
var keyPair = sodium.crypto_box_keypair()
var publicKey = keyPair.publicKey
var privateKey = keyPair.privateKey
var nonce = sodium.randombytes_buf(sodium.crypto_secretbox_NONCEBYTES); // 24 bytes
var salt = sodium.randombytes_buf(sodium.crypto_pwhash_scryptsalsa208sha256_SALTBYTES) // 32 bytes
```

### 2. Next, from the users password, generate a master key using scrypt. 

The masterKey is what will actually be used to encrypt your private key as well as encrypt all of your future account information. Although we could technically use the users password as the masterKey, by running it through the script algorithm we're able to generate a sequence of random letters and numbers which is much harder to figure out than a persons password. But, a user will still be able to get their masterKey as long as they know their password.

```js
// See http://doc.libsodium.org/password_hashing/README.html for masterKey generation

masterKey = sodium.crypto_pwhash_scryptsalsa208sha256(
    "secret", // the user's password
    salt,
    sodium.crypto_pwhash_scryptsalsa208sha256_OPSLIMIT_INTERACTIVE,
    sodium.crypto_pwhash_scryptsalsa208sha256_MEMLIMIT_INTERACTIVE,
    32 // output length in bytes
)
```

### 3. Next you'll want to encrypt your private key.

```js
// See http://doc.libsodium.org/secret-key_cryptography/authenticated_encryption.html for private key encryption

encryptedPrivateKey = sodium.crypto_secretbox_easy(
    privateKey,
    nonce,
    masterKey
)
```

### 4. Next you'll want to build the payload for the request body. 

_Also, you'll need to encode is somehow since at this point everything will just be an array of bytes. We're using Base64._

```js
// See http://doc.libsodium.org/public-key_cryptography/authenticated_encryption.html for encrypting the entire payload to be later decrypted

data = { user: { email: email,
                 public_key: sodium.to_base64(publicKey),
                 encrypted_private_key: sodium.to_base64(encryptedPrivateKey),
                 nonce: sodium.to_base64(nonce),
                 salt: sodium.to_base64(salt)
               }
             }

encrypted_payload = sodium.crypto_box_easy(
    JSON.stringify(data), // turn the hash into a string before encrypting
    nonce,
    sodium.from_base64(minoPublicKey), // Get our public key!
    privateKey // your private key
  )
```

### 5. Last, just put together the JSON hash.
```js
{
    data: encrypted_data,
    public_key: publicKey,
    nonce: nonce
}