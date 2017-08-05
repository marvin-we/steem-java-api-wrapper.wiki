This page explains some additional features offered by SteemJ and provides some examples.

<a name="toc"/>

<b>TOC</b><br>
* [Transaction Builder](#transactionBuilder)
* [Key Generator](#keyGenerator)

<a name="transactionBuilder" />

# Transaction Builder
Will come soon

<a name="keyGenerator" />

# Key Generator
SteemJ offers a class called *KeyGenerator* which can be used to generate new Key pairs accepted by the Steem Blockchain. 

## Generate a new Key Pair 
SteemJ implements the "BrainKey Dictionary" introduced by Graphene. Due to that, SteemJ is able to generate new key pairs without any input from your side. 

```Java
[...]
KeyGenerator keyGenerator = new KeyGenerator();
LOGGER.info("The generated private key is {}", keyGenerator.getPrivateKeyAsWIF());
[...]
```

**Attention:** The keys are generated randomly which makes it impossible to regenerate them if you loose one of the keys. Because of that you should make sure to save all key parts carefully.

```Java
[...]
LOGGER.info("I will write down all following keys because I know that I can't regenerate them:");
LOGGER.info("The generated brain key is {}", keyGenerator.getBrainKey());
LOGGER.info("The generated private key is {}", keyGenerator.getPrivateKeyAsWIF());
LOGGER.info("The generated public key is {}", keyGenerator.getPublicKey().getAddressFromPublicKey());
[...]
```

## Generate multiple Key Pairs
The brain key is typically used to regenerate a password. Therefore you may want to use the same brain key for all keys (posting, active, owner, memo) of an account, so that you only have to keep one brain key in mind. The following snippet shows how to do so using SteemJ.

```Java
[...]
String myBrainKey = KeyGenerator.suggestBrainKey();
KeyGenerator keyGenerator = new KeyGenerator(myBrainKey, 0);
// Save the keys
[...]
// Generate a new key by increasing the sequence:
keyGenerator = new KeyGenerator(myBrainKey, 1);
// Save the keys
[...]
keyGenerator = new KeyGenerator(myBrainKey, 2);
// Save the keys
[...]
```

[Back to TOC](#toc)