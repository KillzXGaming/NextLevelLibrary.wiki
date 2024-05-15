# Hash Calculate (Upper Case)

C# code of converting a string to a uint32 nlg hash.
This type is used by file names, game object properties/components.

```cs        
        uint CalculateHashStringCaseSensitive(string name)
        {
            byte[] data = Encoding.Default.GetBytes(name);

            int h = -1;
            for (int i = 0; i < data.Length; i++)
            {
                int c = (int)data[i];
                if (((c - 65) & 0xFFFFFFFF) <= 0x19)
                    c |= 0x20;

                h = (int)((h * 33 + c) & 0xFFFFFFFF);
            }
            return (uint)h;
        }
```

# Hash Calculate (Not case sensitive)

C# code of converting a string to a uint32 nlg hash.
This type is used by materials, mesh names, and misc stuff.

```cs        
        uint CalculateHashString(string name)
        {
            byte[] data = Encoding.Default.GetBytes(name);

            int h = -1;
            for (int i = 0; i < data.Length; i++)
                h = (int)((h * 33 + (int)data[i]) & 0xFFFFFFFF);

            return (uint)h;
        }
```