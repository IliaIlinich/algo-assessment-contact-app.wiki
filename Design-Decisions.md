# Design Decisions

This page is a short version of the reasoning in my report.

## Why a hash table

The main thing the user does is look up a contact by phone number, so that operation has to be the fastest. I compared these options:

| Structure | Search | Insert | Delete | Why not / why |
|---|---|---|---|---|
| Unsorted list | O(n) | O(1) | O(n) | up to a million comparisons per search |
| Sorted array + binary search | O(log n) | O(n) | O(n) | adding and removing has to shift elements |
| Balanced BST (red-black tree) | O(log n) | O(log n) | O(log n) | keeps order, but I don't need order, phones are encrypted anyway |
| Hash table with chaining | O(1) average, O(n) worst | O(1) average | O(1) average | chosen |

## Why FNV-1a

I've decided to use the 64-bit FNV-1a hash instead of a cryptographic one like SHA-256 mainly because of its speed. The hash only decides which bucket a contact goes into, so it doesn't need to be secure - the encryption does that part. FNV-1a takes each byte, XORs it into the hash and multiplies by the FNV prime, so for a key of around 72 characters it is only a few dozen operations.

```cpp
ull generateHash(const string& encPhone) {
    ull hash = FNVoffset;
    for (char c : encPhone) {
        hash ^= static_cast<unsigned char>(c);
        hash *= FNVprime;
    }
    return hash;
}
```

## Why 2^20 buckets

`TABLE_SIZE = 1 << 20`, which is 1,048,576 buckets. The bucket is `hash % (TABLE_SIZE - 1)`. For a million contacts the load factor is 1,000,000 / 1,048,576 ≈ 0.95, so on average there is less than one contact per bucket. This leaves room for a lot more data too, so it could be used on corporation-level databases of several million records.

## Why separate chaining and not open addressing

The table is `vector<vector<string>>`, so each bucket is a vector of rows that hashed to it.

- With linear probing at a load of 0.95, an unsuccessful search needs around 200 probes on average (Knuth), and the table can't hold more items than it has slots.
- With chaining a search checks about 1 + α ≈ 2 rows at most on average, deleting is just erasing from a short vector, and it keeps working past a load of 1, it just slows down a bit.

The 1,000,000 contact test confirmed this, the longest chain was only 8 (see [[Testing]]).

## Encryption with libsodium

I've decided to use libsodium because it is simple to use while having a good reputation. It uses XChaCha20-Poly1305, which is symmetric authenticated encryption - the same key encrypts and decrypts, and if anyone changes a row in the file it fails to decrypt instead of giving wrong data.

Each row in the file looks like this:

```
encPhone,nonce,encRest
```

- `encRest` is first name, surname, email and address, encrypted with a random nonce
- `encPhone` is the phone encrypted with a nonce made from a keyed hash of the phone itself, so the same phone always encrypts to the same text

That second part is what makes the lookup fast. When the user searches, the typed phone gets encrypted the same way, hashed with FNV-1a, and the bucket is checked by comparing encrypted phones. Only the matching row gets decrypted, so the whole database is never unencrypted in memory.

The key is not hardcoded. A random 256-bit key is made on first run, saved to `<file>.key` and wiped from memory with `sodium_memzero` when the app closes. A limitation is that the key file is next to the data, so a future improvement would be making the key from a password with Argon2 (`crypto_pwhash`).

## Cost of each operation in the app

| Operation | Cost | Why |
|---|---|---|
| Load | O(n) | every row is read once and put in its bucket |
| Find | O(1) average, O(n) worst | encrypt phone, hash, scan one bucket, decrypt one row |
| Add | O(1) average | duplicate check in one bucket, then the row is appended to the file |
| Remove | O(1) in the table, O(n) for the file | the file is rewritten without that row through a `.tmp` file |

I've accepted O(n) for remove because removing happens much less often than searching, and writing to a temporary file first means the contacts file is never left half written if something goes wrong.
