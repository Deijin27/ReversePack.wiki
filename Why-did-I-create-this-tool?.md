This tool was created to help me figure out the data structures in Pokemon Conquest.

Much of the game data is bit packed to use fewer bytes. Say you have two numbers stored as bytes:

```
25 = 00011001
 6 = 00000110
```

If you just put them next to eachother they use up 2 bytes:

`00000110_00011001`

But on the left of the numbers are 0s. If the structure never exceeds `31=00011111` for the first number and `7=00000111` then you always have those initial 0s, thus you can omit them:

`11011001`

This only uses one byte.

They use 32 bit bins, meaning that they fit as much into 32 bits as possible, then move onto the next 32bits. So there is usually some 0s at the end of the 32 bits, and you can be sure that the right edge of a value is at the start of the 32 bits.

I have a function that a value from the structure (`Data` is a `byte[]`):

```c#
public static uint GetMask(int bitCount)
{
    uint mask = 0;
    for (int i = 0; i < bitCount; i++)
    {
        mask = (mask << 1) | 1u;
    }
    return mask;
}

public uint GetUInt32(int index, int bitCount, int offset)
{
    return (BitConverter.ToUInt32(Data, index * 4) >> offset) & GetMask(bitCount);
}

public void SetUInt32(int index, int bitCount, int offset, uint value)
{
    uint mask = GetMask(bitCount);
    uint current = BitConverter.ToUInt32(Data, index * 4);
    uint newValue = (current & ~(mask << offset)) | ((value & mask) << offset);
    BitConverter.GetBytes(newValue).CopyTo(Data, index * 4);
}
```

But just going through blind can be slow, which is why I created this tool to help visualize the data.