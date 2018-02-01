1. Create a class.
1. Add attribute CrossApplication.Core.Contracts.Application.Modules.ModuleAttribute
1. Implement InitializeAsync and ActivateAsync methods from CrossApplication.Core.Contracts.Application.Modules.IModule interface.
1. Copy dlls to client "Module" folder. 

e.g. (in msbuild project file)
`<Target Name="AfterBuild">`
  `<Copy SourceFiles="$(OutputPath)CrossApplication.Photos.Wpf.dll" DestinationFolder="..\..\Wpf\CrossApplication.Wpf.Application\$(OutputPath)Modules\" ContinueOnError="false" />`
`</Target>`