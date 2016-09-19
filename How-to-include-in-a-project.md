To include moq in your project directly without using a compiled assembly, make sure to disable the current compiler warnings:

3014;3001;3003;3021

and edit your project file adding the following:

```xml
<Compile Include="..\__submodules\moq\spikes\v5\moq.sdk\**\*.cs" Exclude="..\__submodules\moq\spikes\v5\Moq.Sdk\Properties\AssemblyInfo.cs">
  <Link>Refs\moq.sdk\%(RecursiveDir)%(FileName)</Link>
</Compile>
<Compile Include="..\__submodules\moq\spikes\v5\moq\**\*.cs" Exclude="..\__submodules\moq\spikes\v5\Moq\Properties\AssemblyInfo.cs">
  <Link>Refs\moq\%(RecursiveDir)%(FileName)</Link>
</Compile>
```

You also have to include castle.core code ( https://github.com/Convey-Compliance/Castle.Core-READONLY ) if you don't have it already:

```xml
<Compile Include="..\__submodules\Castle.Core-READONLY\src\Castle.Core\**\*.cs" Exclude="..\__submodules\Castle.Core-READONLY\src\Castle.Core\Core\Resource\_ConfigResource.cs">
  <Link>Refs\Castle.Core\%(RecursiveDir)%(FileName)</Link>
</Compile>
```

Replace this path ..\__submodules\moq and ..\__submodules\Castle.Core-READONLY with whatever path you used to clone this submodule.