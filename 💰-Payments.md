![Dashboard Screen](https://raw.githubusercontent.com/Our-Company-Ltd/our.orders/master/branding/OO_Screens/OO_Payments_01.png)

# Add more payment services:
- [Stripe](#stripe)
- [PayPal](#paypal)
- [PostFinance](#postfinance)

## <a name="stripe"></a> 💳 Stripe
1. **Install Package**   
  Use the `Our.Orders.stripe` NuGet package manager inside Visual Studio, Xamarin Studio, or run the following command:
  Package Console:
  ```
  PM> Install-Package Our.Orders.stripe
  ```
  .Net CLI:
  ```
  dotnet add package Our.Orders.stripe
  ```

2. **Add to startup**

  ``` csharp
  public void ConfigureServices(IServiceCollection services, ...)
  {
    var stripeSecretKey = "your stripe secret key";
    var stripePublishableKey = "your stripe publishable production";

    ...
    services
      .AddOurOrders()
      ...
      .UseStripe(stripeSecretKey, stripePublishableKey);
    ...
  }
  ```
3. **Launch the app & test**
You should now have the possibility to pay by Stripe in the checkout view.

## <a name="paypal"></a> Paypal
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

## <a name="postfinance"></a> PostFinance
1. **Install Package**   
  Use the `Our.Orders.postfinance` NuGet package manager inside Visual Studio, Xamarin Studio, or run the following command:
  Package Manager Console:
  ```
  PM> Install-Package Our.Orders.postfinance
  ```
  .Net CLI:
  ```
  dotnet add package Our.Orders.postfinance
  ```

2. **Add to startup**

  ``` csharp
  public void ConfigureServices(IServiceCollection services, ...)
  {
    var postFinancePSPID = "your postFinance PSPID";
    var postFinanceCOM = "your postFinance COM (company name)";
    var postFinanceUSERID = "your postFinance USERID";
    var postFinancePSWD = "your postFinance PSWD";
    var postFinanceSHASIGN = "your postFinance SHASIGN";

    ...
    services
      .AddOurOrders()
      ...
      .UsePostFinance(postFinancePSPID, postFinanceCOM, postFinanceUSERID, postFinancePSWD, postFinanceSHASIGN, true);
    ...
  }
  ```
3. **Launch the app, test & move to production**
You should now have the possibility to pay by PostFinance in the checkout view. As soon as you are ready for production, switch the debug mode (last argument of  from `UsePostFinance`) from `true` to `false` to accept payments.