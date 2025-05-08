[Official documentation](https://github.com/microsoft/TestAdapterForGoogleTest/wiki/Development-Knowledge-Base)

## Steps

* msbuild ResolveTTs.proj
* Tools\RemoveGtaProjects.ps1

Extension will be under `out\binaries\GoogleTestAdapter\Debug\Packaging.TAfGT`

# How to build / register DIA component

```
cd C:\Program Files\Microsoft Visual Studio\2022\Professional\DIA SDK
midl /I "%VSINSTALLDIR%\DIA SDK\include" "%VSINSTALLDIR%\DIA SDK\idl\dia2.idl" /tlb dia2.tlb
tlbimp dia2.tlb
regsvr32 msdia140.dll
```

Then, copy msdia140.dll in DiaResolver folders.

# How to get googletest packages

Download from NuGet:
- https://www.nuget.org/packages/Microsoft.googletest.v140.windesktop.msvcstl.dyn.rt-dyn
- https://www.nuget.org/packages/Microsoft.googletest.v140.windesktop.msvcstl.static.rt-dyn
- https://www.nuget.org/packages/Microsoft.googletest.v140.windesktop.msvcstl.static.rt-static

Copy the nupkg under GoogleTestAdapter/Packages

# Other issues

## NuGet Credentials

Remove / rename the NuGet.config file at the root of the project.

## Missing DIA symbols

- Re-import the COM component in the project
- Replace the `Microsoft.Dia` namespace by `Dia2Lib`

## Missing metadata file for Common.Dynamic.GTA

Remove project reference to `Common.Dynamic.GTA.csproj` in `TestAdapter.Tests.csproj`