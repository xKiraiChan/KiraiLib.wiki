**Use the loader instead of the standalone for other mods that may need a more recent version**

There are 6 ways to load the library correctly:
  - (Loader or Standalone) Using Assembly.Load with the bytes
  - (Loader or Standalone) Placing the DLL into the same folder as VRChat.exe
  - (Loader) Adding the mod to MelonHandler.Mods
  - (Loader) Placing the mod into the mods folder
  
Here is an example of the first loading method using a manifest resource stream to get the bytes
```cs
public class KiraiMod : MelonMod
{
    static KiraiMod() // .cctor
    {
        // See https://stackoverflow.com/a/15277711/9281083
        Stream stream = Assembly.GetExecutingAssembly().GetManifestResourceStream("KiraiMod.Lib.KiraiLibLoader.dll");
        MemoryStream mem = new MemoryStream((int)stream.Length);
        stream.CopyTo(mem);

        Assembly.Load(mem.ToArray());

        // Action is required otherwise the entire method will fail to load
        new Action(() => KiraiLibLoader.Load())();
    }
}
```