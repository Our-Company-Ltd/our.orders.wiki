### Link to Campaign Monitor
1. **Install Package**   
  Use the `Our.Orders.Campaignmonitor` NuGet package manager inside Visual Studio, Xamarin Studio, or run the following command:
  Package Manager Console:
  ```
  PM> Install-Package Our.Orders.Campaignmonitor
  ```
  .Net CLI:
  ```
  dotnet add package Our.Orders.Campaignmonitor
  ```

2. **Add to startup**

  ``` csharp
  public void ConfigureServices(IServiceCollection services, ...)
  {
    var campaignMonitorApiKey = "yourAPIKey";
    var campaignMonitorListId = "yourListID";
    ...
    services
      .AddOurOrders()
      ...
      .UseCampaignMonitor(campaignMonitorApiKey, campaignMonitorListId);
    ...
  }
  ```
3. **Launch the app & test**
You should now see a floating action in the client detail screen to instantly add the subscriber to your campaign monitor list