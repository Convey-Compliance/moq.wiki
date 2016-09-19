To include moq in your project directly without using a compiled assembly, make sure to disable the current compiler warnings:

<NoWarn>3014;3001;3003;3021</NoWarn>

and edit your project file adding the following:

    <Compile Include="..\__submodules\moq\spikes\v5\moq.sdk\**\*.cs" Exclude="..\__submodules\moq\spikes\v5\Moq.Sdk\Properties\AssemblyInfo.cs">
      <Link>Refs\moq.sdk\%(RecursiveDir)%(FileName)</Link>
    </Compile>
    <Compile Include="..\__submodules\moq\spikes\v5\moq\**\*.cs" Exclude="..\__submodules\moq\spikes\v5\Moq\Properties\AssemblyInfo.cs">
      <Link>Refs\moq\%(RecursiveDir)%(FileName)</Link>
    </Compile>

Replace this path ..\__submodules\moq with whatever path you used to clone this submodule.