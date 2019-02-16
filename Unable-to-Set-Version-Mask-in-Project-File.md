## An alternative mask solution

If you are having difficulty setting the version mask in your .csproj file, or you simply don't want to set a mask in your project file, as of AAV 1.0.14, you can specify a `Version Mask Override`. AAV will combine your `Version Mask Override` elements and your project file's version elements to generate a single, merged mask.

#### A simple example

In this example, we are going to create a mask which automatically increments your version patch value.  

**Step 1: Set your project's app version**  
Set your project file's `<Version>` element like normal e.g. `3.4.0`. As before, you still control the major and minor values, and as before we will be managing the patch value automatically. Your patch value doesn't need to be 0, but whatever value you do set will be getting overwritten, so do bare this in mind.

**Step 2: Create a Version Mask Override**  
In AAV, set the `Version Mask Override` field to `0.0.$`. As before, we have replaced the patch value with a $ symbol, indicating we want AAV to automatically increment and manage the element. It is important that you still apply the correct version format `0.0.0`.

**Done!**  
That's it, that's all you need to do. When AAV runs during your build process, the value in your `<Version>` element will be merged with the value in the `Version Mask Override` field creating the mask `3.4.$`. AAV will then use this mask to generate your new version number as before.

> **VS Build Error:** This should provide a solution to anyone that may be having difficulty setting the mask in their app's project file due to the following build error *NETSDK1 Invalid NuGet version string*.

#### A little more detail

Where this method varies slightly is with the mask override, and it's non-masked values (in the above example, major and minor). AAV does not really care what the un-masked values are, it only cares if it finds a $ symbol. That being said, It is important you provide a mask in the correct version format e.g. `n.n.n` where `n` is an integer or a `$` symbol.  

AAV will iterate over each element of the mask, Major, Minor and Patch. If a `$` symbol is found, the corresponding elements retrieved from the `<Version>` element will be replaced. Unmasked values will not be altered.