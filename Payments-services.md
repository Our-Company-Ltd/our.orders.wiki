## Add payment services:
- [Stripe](#stripe)
- [PayPal](#paypal)
- [PostFinance](#postfinance)

## <a name="paypal"></a> Add Paypal
1. **Install Package**   
  Use the `Our.Orders.paypal` NuGet package manager inside Visual Studio, Xamarin Studio, or run the following command:
  Package Manager Console:
  ```
  PM> Install-Package Our.Orders.paypal
  ```
  .Net CLI:
  ```
  dotnet add package Our.Orders.paypal
  ```

2. **Add to startup**

  ``` csharp
  public void ConfigureServices(IServiceCollection services, ...)
  {
    var clientIdSandbox = "your client id sandbox";
    var clientIdProduction = "your client id production";
    var secretSandbox = "your secret sandbox";
    var secretProduction = "your secret production";

    ...
    services
      .AddOurOrders()
      ...
      .UsePayPal(clientIdSandbox, clientIdProduction, secretSandbox, secretProduction, "sandbox");
    ...
  }
  ```
3. **Launch the app, test & move to production**
You should now have the possibility to pay by Paypal in the checkout view. As soon as you are ready for production, switch the environment from `sandbox` to `production` to accept payments.