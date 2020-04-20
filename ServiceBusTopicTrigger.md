What is required:
1)Azure core tools: https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=windows%2Ccsharp%2Cbash
Contains extensions: NPM will add
2)Ex service bus extension to be added in extensions.csproj ex: Service bus
Use dot net install from CLI or azure core tools should fetch it:
Install-Package Microsoft.Azure.WebJobs.Extensions.ServiceBus -Version 4.1.1
EX: line csproj    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.ServiceBus" Version="4.1.1" />
3)NuGet.config -> check in Appdata/Roaming folder
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<config>
    <add key="HTTP_PROXY" value="http://proxy/" />
  </config>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  </packageSources>
</configuration>
4)For host.json: https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-output?tabs=csharp#host-json  + add extensions.bundle
5)For localsettings.json: 
Use general setting, Apart from that use below for local, for actual dev have to create azure job storage
"AzureWebJobsStorage": "UseDevelopmentStorage=true",
"AzureWebJobsDashboard": "UseDevelopmentStorage=true",
6)Local Emulator for Job Storage: https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator
AzureStorageEmulator.exe init            : Initialize the emulator database and configuration.
    AzureStorageEmulator.exe start           : Start the emulator.
    AzureStorageEmulator.exe stop            : Stop the emulator.
    AzureStorageEmulator.exe status          : Get current emulator status.
    AzureStorageEmulator.exe clear           : Delete all data in the emulator.
7)Creation: Use Queue or topic based on request: https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger?tabs=java#example
Configure logger properly, we can see response encrypted as String

8)Code examples: https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-java-how-to-use-queues