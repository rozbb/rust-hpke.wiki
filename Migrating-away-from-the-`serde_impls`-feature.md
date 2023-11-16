Since version 0.12, there is no more `serde_impls` feature in `hpke`. This means that `serde::{Serialize, Deserialize}` are no longer implemented for `AeadTag`, `PublicKey`, or `PrivateKey` (for any `kem::{PublicKey, PrivateKey}`).

If you were using these serde implementations and absolutely **must** maintain compatibility with the previous format, here's what you can do. (Note: if you aren't in the situation where you need to maintain compatiblity, you should consider how precisely you want to serialize fixed-length byte sequences in your format. There are a lot of options and it can make a big difference. See the discussion [here](https://github.com/rozbb/rust-hpke/pull/53)).

First, import `generic_array`. Versions `0.14` and `1.x.x` are fine.

Now suppose you have a struct like
```rust
#[derive(Serialize, Deserialize)]
struct HpkeStuff {
    public_key: HpkePublicKey,
    private_key: HpkePrivateKey,
    encapsulated_key: HpkeEncappedKey,
    // ...
}
```
where
```rust
type HpkePublicKey = <DhP256HkdfSha256 as Kem>::PublicKey;
type HpkePrivateKey = <DhP256HkdfSha256 as Kem>::PrivateKey;
type HpkeEncappedKey = <DhP256HkdfSha256 as Kem>::EncappedKey;
```
or something like that.

We will not be able to assume `public_key`, `private_key`, and `encapsulated_key` have serde impls anymore. So we apply a [field attribute](https://serde.rs/field-attrs.html#with) to tell serde what to do with them. Specifically, we change the struct def to
```rust

#[derive(Serialize, Deserialize)]
struct HpkeStuff {
    #[serde(with = "serde_pubkey")]
    public_key: HpkePublicKey,
    #[serde(with = "serde_privkey")]
    private_key: HpkePrivateKey,
    #[serde(with = "serde_encapped_key")]
    encapsulated_key: HpkeEncappedKey,
    // ...
}
```

What are `serde_pubkey` and friends? They're modules that we define now:
```rust
use generic_array::GenericArray;
use hpke::{
    kem::{Kem as KemTrait},
    Deserializable, Serializable,
};
use serde::{de::Error, Deserialize, Deserializer, Serialize, Serializer};

// A previous version of hpke had serde impls. For backwards compatibility, we re-implement that
// here. All this is is casting to/from GenericArray, and using GenericArray's serde impl, just as
// the original did it.

pub(crate) mod serde_pubkey {
    use super::*;

    pub(crate) fn serialize<S: Serializer>(
        public_key: &HpkePublicKey,
        serializer: S,
    ) -> Result<S::Ok, S::Error> {
        let arr = public_key.to_bytes();
        arr.serialize(serializer)
    }

    pub(crate) fn deserialize<'de, D: Deserializer<'de>>(
        deserializer: D,
    ) -> Result<HpkePublicKey, D::Error> {
        let arr =
            GenericArray::<u8, <HpkePublicKey as Serializable>::OutputSize>::deserialize(
                deserializer,
            )?;
        HpkePublicKey::from_bytes(&arr).map_err(D::Error::custom)
    }
}

pub(crate) mod serde_privkey {
    use super::*;
    use hpke::Serializable;

    pub(crate) fn serialize<S: Serializer>(
        private_key: &HpkePrivateKey,
        serializer: S,
    ) -> Result<S::Ok, S::Error> {
        let arr = private_key.to_bytes();
        arr.serialize(serializer)
    }

    pub(crate) fn deserialize<'de, D: Deserializer<'de>>(
        deserializer: D,
    ) -> Result<HpkePrivateKey, D::Error> {
        let arr =
            GenericArray::<u8, <HpkePrivateKey as Serializable>::OutputSize>::deserialize(
                deserializer,
            )?;
        HpkePrivateKey::from_bytes(&arr).map_err(D::Error::custom)
    }
}

pub(crate) mod serde_encapped_key {
    use super::*;

    pub(crate) fn serialize<S: Serializer>(
        encapped_key: &HpkeEncappedKey,
        serializer: S,
    ) -> Result<S::Ok, S::Error> {
        let arr = encapped_key.to_bytes();
        serializer.serialize_bytes(&arr)
    }

    pub(crate) fn deserialize<'de, D: Deserializer<'de>>(
        deserializer: D,
    ) -> Result<HpkeEncappedKey, D::Error> {
        let arr =
            GenericArray::<u8, <HpkeEncappedKey as Serializable>::OutputSize>::deserialize(
                deserializer,
            )?;
        HpkeEncappedKey::from_bytes(&arr).map_err(D::Error::custom)
    }
}
```

And that's it. Now everything should work exactly as before.