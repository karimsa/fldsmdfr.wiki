There were a few goals for what the security behind fldsmdfr should be:

 1. **It should be as lightweight as possible with minimal dependencies.**
    This is so that we can ensure support for fldsmdfr across as many systems as possible,
    even the simplest ones. It is also to ensure that fldsmdfr stays as lightweight
    as possible.

 2. **There should be out-of-the-box support for perfect-forward-secrecy.** The motivations
    for this should be self-evident.

 3. **It should be extensible so that customization does not require changing any fldsmdfr code**.

 4. **It should support high volume data and high number of clients.**

### The Key-Exchange

Each player in a fldsmdfr network (including both server and client) has its own ECDH key pair that should be generated before connecting. These keypairs are static and the clients which connect to each other must also have each others public keys stored statically. It is vital that these keypairs be kept secret otherwise all connections and data sent over the network wil be compromised.

#### Client-side

Every fldsmdfr connection starts with the client initiating a request to connect, which consists of three parts:

 1. A unique key to be used as the client's identifier (this can be a simple username/server name such as "bob" or "bob.com").
 2. The public key of the client's newly generated keypair (the keypair should be generated at this step).
 3. A static map of the client's supported events in JSON format.
 4. An End-of-Transmission (EOT) byte.

However, this data should not be sent over the network as raw data. Parts 2, 3, & 4 are concatenated into a byte buffer and encrypted using the shared secret derived using the client's static private key and the server's statis public key.

When the server receives this handshake request, it uses the client's identifier to lookup the correct static keypair to use for the key exchange and derives the same ECDH shared secret that the client used to encrypt the sensitive parts of the handshake. The handshake is then decrypted, and the server temporarily stores (in-memory) the client's session key along with the client's event map.

#### Server-side

The server responds to the handshake with a very similar payload, except there is no raw data contained in the server's payload - the entirety of it is encrypted using the shared secret that was used for the client-side handshake. The payload has 3 parts:

 1. The public key of the server's newly generated keypair (the keypair should be generated at this step).
 2. A static map of the server's supported events in JSON format.
 3. An End-of-Transmission (EOT) byte.

This payload is concatenated as a byte buffer, then encrypted using the shared secret.

### After the key-exchange

Once both clients have exchanged their handshake payloads, they both have sufficient information to proceed forwards with the connection. All data from hereonforth is compressed using the fldsmdfr static map-based compression algorithm and encrypted using the session's shared secret.

The session's shared secret is obtained using the keypairs that were exchanged during the handshake. This should only be stored in-memory.

#### Notes

 - The private key of either client should never be exchanged over the connection.
 - The session's keypair should never be the same as the static keypair.
 - Session keypairs should only ever be stored in-memory.
 - Session secrets should never be sent over the network.