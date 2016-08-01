Send and Receive Push Notifications on iOS, Android, and Windows 
=================================================================

Overview
--------

Azure Notification Hubs provide an easy-to-use infrastructure that enables you to send mobile push notifications from any backend (in the cloud or on-premises) to all major platforms, including—iOS, Android, and Windows.

With Notification Hubs you can easily send cross-platform, personalized push notifications, abstracting the details of the different platform notification systems (PNSs). With a single API call, you can target individual users or entire audience segments containing millions of users, across all their devices at the same time.

Push notifications drive better engagement with your app users. Send breaking news, enterprise-wide announcements, and location-based coupons.

This tutorial shows you how to use Azure Notification Hubs to send and receive push notifications in the Shopping Demo App. The app sends and receives notifications when items are sold.

<img src="media/PushNotifications/image1.png" width="566" height="289" />

Prerequisites
=============

Sign up for Microsoft Azure
---------------------------

You need an Azure account to complete this tutorial. You can:

-   [Open an Azure account for free](https://azure.microsoft.com/pricing/free-trial/?WT.mc_id=A261C142F). You get credits that can be used to try out paid Azure services. Even after the credits are used up, you can keep the account and use free Azure services and features, such as the Web Apps feature in Azure App Service.

-   [Activate Visual Studio subscriber benefits](https://azure.microsoft.com/pricing/member-offers/msdn-benefits-details/?WT.mc_id=A261C142F). Your Visual Studio subscription gives you credits every month that you can use for paid Azure services.

-   Get credits every month by joining to [Visual Studio Dev Essentials](https://www.visualstudio.com/products/visual-studio-dev-essentials-vs).

If you want to get started with Azure App Service before you sign up for an Azure account, go to [Try App Service](http://go.microsoft.com/fwlink/?linkid=523751&clcid=0x409). There, you can immediately create a short-lived starter mobile app in App Service—no credit card required, and no commitments.

Set up the development environment
----------------------------------

To start, set up your development environment by installing the latest version of the [Azure SDK](https://www.microsoft.com/web/handlers/webpi.ashx/getinstaller/VWDOrVs2015AzurePack.appids) and [Xamarin](https://www.xamarin.com/platform)

-   [Visual Studio 2015](https://go.microsoft.com/fwlink/?linkid=746481&clcid=0x409)

-   [Visual Studio 2013](https://go.microsoft.com/fwlink/?linkid=746482&clcid=0x409)

-   [SQLite for Universal Windows Platform](https://visualstudiogallery.msdn.microsoft.com/4913e7d5-96c9-4dde-a1a1-69820d615936)

If you do not have Visual Studio installed, use the link for Visual Studio 2015, and Visual Studio will be installed along with the SDK.

Setting up Push Notifications in server side
--------------------------------------------

### Setting up the Notification Hub

The first step is creating a Notification Hub in your Azure account. Setup may vary by platform. Please see the documentation below for setup by platform:

-   Android

    -   [Enable Google Cloud Messaging](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-push-notifications-android-gcm/#enable-google-cloud-messaging)

    -   [Configure you notification hub](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-push-notifications-android-gcm/#configure-your-notification-hub)

-   iOS

    -   [Generate the Certificate Signing Request file](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-ios-push-notification-apns-get-started/#generate-the-certificate-signing-request-file)

    -   [Register your app for push notifications](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-ios-push-notification-apns-get-started/#register-your-app-for-push-notifications)

    -   [Create a provisioning profile for the app](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-ios-push-notification-apns-get-started/#create-a-provisioning-profile-for-the-app)

    -   [Configure your notification hub](https://azure.microsoft.com/en-us/documentation/articles/xamarin-notification-hubs-ios-push-notification-apns-get-started/#configure-your-notification-hub)

-   Windows 10 Mobile

    -   [Register your app for the Windows Store](https://azure.microsoft.com/en-us/documentation/articles/notification-hubs-windows-store-dotnet-get-started-wns-push-notification/#register-your-app-for-the-windows-store)

    -   [Configure your notification hub](https://azure.microsoft.com/en-us/documentation/articles/notification-hubs-windows-store-dotnet-get-started-wns-push-notification/#configure-your-notification-hub)

Once you configure the Notification Hub by platform, you can send debug push notifications manually. You will need to define a trigger in your API to send them.

### Sending pushes from the Mobile App

Shopping Demo App client apps consume a Mobile App API to interact with the data. When you tap to buy an item, the app calls the API that triggers a Push Notification.

Invoke the API with the item to buy:

```c#
public async Task BuySaleItemAsync(SaleItem item)
{
    try
    {
        bool buySucceeded = await this.MobileService.InvokeApiAsync<SaleItem, bool>("buy", item);

        if (buySucceeded)
        {
            await UserDialogs.Instance.AlertAsync("Thanks for buying this item");
        }
    }
}
```

At this point, the app can send push notifications, but you still need to connect the client apps to the app Notification Hub.

Setting up Push Notifications in client side
--------------------------------------------

The Push Notifications scenario happens in the client app and delivers a single push when you tap to buy an item. In order to make the demo self-sufficient, the push is sent to every device, although it should be sent to the owner of the item in a real scenario.

The subscription is made in a similar way in each platform thanks to the client SDKs, although differ a little bit to fit to each platform.

### Xamarin.Android

In Android the subscription happens in [MainActivity.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.Droid/Activities/MainActivity.cs) and [AndroidPushService.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.Droid/Services/AndroidPushService.cs):

```c#
await AndroidPushService.Register(null);
```

### Xamarin.iOS

In iOS, the entry point [AppDelegate.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.iOS/AppDelegate.cs) is the one in charge of managing the subscription, or registration as Apple calls this part.

### Windows 10 Mobile

[MainPage.xaml.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.UWP/Pages/MainPage.xaml.cs) takes control on the subscription:

```c#
private async Task InitNotificationsAsync()
{
     // Get a channel URI from WNS.
     var channel = await Windows.Networking.PushNotifications.PushNotificationChannelManager
         .CreatePushNotificationChannelForApplicationAsync();

     await SaleItemDataService.Instance.MobileService.GetPush().RegisterAsync(channel.Uri);
}
```

Learn more
----------

-   [Azure Notification Hubs](https://azure.microsoft.com/en-us/services/notification-hubs/)

-   [Notification Hubs documentation](https://azure.microsoft.com/en-us/documentation/services/notification-hubs/)

-   [Add push notifications to your app](https://azure.microsoft.com/en-us/documentation/articles/notification-hubs-ios-apple-push-notification-apns-get-started/)

For more information, please visit <http://azure.com/xamarin>