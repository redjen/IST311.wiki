The String generators are setup into two components: random cryptographic generation for passwords, and random generation for all other operations.

**CryptoRandomSeed**

Crypto random seed uses the SecureRandom object to create a cryptographically secure seed, useful for passwords, and salts. It can either be instantiated using an integer seed

    CryptoRandomSeed seed = new CryptoRandomSeed();
    String seedGen = seed.generate(16);

With a default seed 

    CryptoRandomSeed seed = new CryptoRandomSeed();
    String seedGen = seed.generate();

Or as a static method

    String seed = CryptoRandomSeed.create();

There is a second static method that can be used to pass a byte[] seed for generation

    String seed = CryptoRandomSeed.create(new[] {1,2,3,4,5});

**UidSeed**

UidSeed is the second object that can be used to generate a seed. It uses the built in UID class.
It can be instantiated or called by static methods. 

To generate a random uuid:

    UidSeed seed = new UidSeed();
    String result = seed.generate();

To generate a random uuid with a seed:

    UidSeed seed = new UidSeed();
    String result = seed.generate(1000);

To generate a random uuid with a minimum and maximum bit value:

    UidSeed seed = new UidSeed(min,max);
    String result = seed.generate(0);

The object will use minimum and maximum when they are not set to -1.

To generate a seed statically

    UidSeed.create()

To generate a seed statically with a minimum and maximum

    UidSeed.create(minimum,maximum);



