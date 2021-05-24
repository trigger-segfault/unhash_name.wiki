## Lookup hash with custom prefix

Say we have a table of known hashes: `[ "foobar", "baz", "hello", "world" ]` (`[0x9ef61f95, 0x78240498, 0x3610a686, 0x3a771143]`)

And we have an unknown hash: `"_page_hello"` (`0x33daa928`)

If we know (or want to test against) the prefix: `"_page_"`, we can create a selection of values with our unknown hash to lookup in our hash table.

This method requires that we either **A:** Know the length of the hashed value, or **B:** Are willing to perform a lookup in the hash table multiple times, with a set of likely lengths.

### Lookup value creation

In this example, length **does not** include the length of our prefix. In essence, we want to use the lengths for the hashes in our lookup table.

Based on the hashes in our table, we would want to try the following for lengths: `[ 6, 3, 5 ]`

```cs
uint UnprefixHash(uint value, string prefix, int length) {
    byte[] pad = new byte[length];
    return value ^ Crc32(pad) ^
           Crc32(pad, Crc32(prefix));
}
```

For our example case, this would produce the following:

```cs
// our unknown value
Crc32("_page_hello") ^ Crc32("\0\0\0\0\0") ^
  Crc32("_page_\0\0\0\0\0");
```

Which will be identical to the value of:

```cs
Crc32("hello")
```

Allowing us to use the lookup table without recalculating for the custom prefix `"_page_"`.

### In practice

```cs
Dictionary<uint, string> Table = new Dictionary<uint, string> {
    { Crc32("foobar"), "foobar" },
    { Crc32("baz"),    "baz"    },
    { Crc32("hello"),  "hello"  },
    { Crc32("world"),  "world"  },
};
uint unkValue = Crc32("_page_hello");
string prefix = "_page_";
var lengths = Enumerable.Range(1, 7);

foreach(int length in lengths) {
    uint value = UnprefixHash(unkValue, prefix, length);
    if(Table.TryGetValue(value, our string postfix)) {
        Console.WriteLine( $"{unkHash:x8}: " +
          $"Found match \"{prefex}{postfix}\", " +
          $"with prefix \"{prefix}\" at length {length}");
    }
}
```

#### Output

```cmd
33daa928: Found match "_page_hello", with prefix "_page_" at length 5
```