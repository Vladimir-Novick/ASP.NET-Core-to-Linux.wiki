 You must want to modify an  project file: <project name>.csproj

Insert Linux runtime options into PropertyGroup section:

       <PropertyGroup>
			<AssemblyTitle>MicroServiceBePro.StaticTables</AssemblyTitle>
			<TargetFramework>netcoreapp1.1</TargetFramework>
			<AssemblyName>StaticLoader</AssemblyName>
			<PackageId>StaticLoader</PackageId>
			<NetStandardImplicitPackageVersion>1.6.1</NetStandardImplicitPackageVersion>
			<PackageTargetFallback>$(PackageTargetFallback);dnxcore50</PackageTargetFallback>
			<GenerateAssemblyConfigurationAttribute>false</GenerateAssemblyConfigurationAttribute>
			<GenerateAssemblyCompanyAttribute>false</GenerateAssemblyCompanyAttribute>
			<GenerateAssemblyProductAttribute>false</GenerateAssemblyProductAttribute>
		</PropertyGroup>
  
  insert new lines :
  
		  <RuntimeIdentifiers>win7-x64;win7-x86;ubuntu.16.04-x64;</RuntimeIdentifiers>
		  <SuppressDockerTargets>True</SuppressDockerTargets>
		  
  PropertyGroup section look like here:
	
	       <PropertyGroup>
			<AssemblyTitle>MicroServiceBePro.StaticTables</AssemblyTitle>
			<TargetFramework>netcoreapp1.1</TargetFramework>
			<AssemblyName>StaticLoader</AssemblyName>
			<PackageId>StaticLoader</PackageId>
			
			<PreserveCompilationContext>true</PreserveCompilationContext>
			<RuntimeIdentifiers>win7-x64;win7-x86;ubuntu.16.04-x64;</RuntimeIdentifiers>
			<SuppressDockerTargets>True</SuppressDockerTargets>
			

			<GenerateAssemblyConfigurationAttribute>false</GenerateAssemblyConfigurationAttribute>
			<GenerateAssemblyCompanyAttribute>false</GenerateAssemblyCompanyAttribute>
			<GenerateAssemblyProductAttribute>false</GenerateAssemblyProductAttribute>
		</PropertyGroup>