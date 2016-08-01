Allow your app to work offline and sync after with Offline Data Sync
====================================================================

Overview
--------

Mobile users need to access data at all times, on and offline. Use offline data sync to make sure your users can view, create, and modify data, even when they experience connectivity issues or are offline.

The Azure Mobile SDK includes offline data sync capabilities, creating apps that remain functional without a network connection. When apps are in offline mode, users can access, create, and modify data of any type. Changes are stored locally, and, when the app detects a network connection, checks for conflicts with Azure Mobile App backend, and synchronizes locally stored data accordingly.

When your app is in offline mode, users can still create and modify data, which will be saved to a local store. When the app is back online, it can synchronize local changes with your Azure Mobile App backend. The feature also includes support for detecting conflicts when the same record is changed on both the client and the backend. Conflicts can then be handled either on the server or the client.

Apps render information from a remote server. When users experience connectivity issues or are offline, a common development practice is to keep a local version of the information. However, this approach is not optimal.

Azure’s Offline Data Sync helps developers solve offline scenarios with few lines of code. Offline Data Sync allows to push and pull data on demand. If eventually the Internet connection breaks up, the client automatically pulls data recovers from local storage.

This tutorial will show you how to enable Offline Data Sync in the Shopping Demo App.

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

To start, set up your development environment by installing the latest version of the [Azure SDK](https://www.microsoft.com/web/handlers/webpi.ashx/getinstaller/VWDOrVs2015AzurePack.appids) and [Xamarin](https://www.xamarin.com/platform).

-   [Visual Studio 2015](https://go.microsoft.com/fwlink/?linkid=746481&clcid=0x409)

-   [Visual Studio 2013](https://go.microsoft.com/fwlink/?linkid=746482&clcid=0x409)

-   [SQLite for Universal Windows Platform](https://visualstudiogallery.msdn.microsoft.com/4913e7d5-96c9-4dde-a1a1-69820d615936)

If you do not have Visual Studio installed, use the link for Visual Studio 2015, and Visual Studio will be installed along with the SDK.

Enabling Offline Data Sync in client side
-----------------------------------------

The following tutorial is focused the Shopping Demo App’s home page, where users can see a collection of items to be sold.

<img src="media/OfflineDataSync/image1.png" width="216" height="385" />

The Shopping Demo App consumes a Web App deployed in Azure. Start by building and deploying the “[Xamarin.Azure.Backend](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Xamarin.Azure.Backend.sln)” solution.

The Xamarin.Azure.Backend project provides a shared API that enables offline sync within Xamarin.Android, Xamarin.iOS and Windows 10 Mobile project. On this project, you also need to use the NuGet package [Microsoft.Azure.Mobile.Client.SQLiteStore](https://www.nuget.org/packages/Microsoft.Azure.Mobile.Client.SQLiteStore/) for every platform.

The collection view which shows items in the home page consumes the [SaleItemDataService](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp/Services/SaleItemDataService.cs) class, wrapping the initialization and retrieval of elements.

Every platform must call `SaleItemDataService.Initialize()` before pulling items:

```c#
public async Task Initialize()
{
    const string path = "syncstore.db";
    //Create our client
    this.MobileService = new MobileServiceClient(AppSettings.ApiAddress);
    //setup our local sqlite store and intialize our table
    var store = new MobileServiceSQLiteStore(path);
    store.DefineTable&lt;SaleItem&gt;();
    await this.MobileService.SyncContext.InitializeAsync(store);
    //Get our sync table that will call out to azure
    this.saleItemsTable = this.MobileService.GetSyncTable&lt;SaleItem&gt;();
}
```

This method initializes the SQLite local storage (just for the very first time), instantiates the client which will let us consume the Web API, and gives the app a “sync. table” for the sale items. This table is a mirror of the data available in Azure, letting us work with it locally and, finally, pushing everything to the cloud.

From client platforms we will consequently call `SaleItemDataService.GetSaleItems()`, which assures saleItemsTable is synced prior to projecting the list back to the views.

The important bits regarding data syncing happen in the following lines of code:

```c#
await this.MobileService.SyncContext.PushAsync();
await this.saleItemsTable.PullAsync("allSaleItems", this.saleItemsTable.CreateQuery());
```

Two things happen here which are noticeable:

1.  Every modification is pushed to Azure in advance.

2.  The latest version of the data from Azure, regarding sale items, is downloaded to the client.

That way we assure data to represent is coherent with data stored in Azure, including data changes performed by the user locally.

### Xamarin.Android

`SaleItemFragment.PopulateWithData()` does the initialization and retrieval of items:

```c#
private async Task PopulateWithData()
{
    var dataService = new SaleItemDataService();
    await dataService.Initialize();
    var items = await dataService.GetSaleItems();
    this.saleItems.AddRange(items);
    this.saleRecyclerAdapter.NotifyDataSetChanged();
}
```

### Xamarin.iOS

`MainViewController.LoadSaleItems()` is in charge of retrieving data and assigning it to the items source:

```c#
private async Task LoadSaleItems()
{
    UserDialogs.Instance.ShowLoading("Loading...");
    IEnumerable&lt;SaleItem&gt; data = await SaleItemDataService.Instance.GetSaleItems();
    saleItemsSource.Items = data;
    SaleItemsCollectionView.ReloadData();
    UserDialogs.Instance.HideLoading();
}
```

Initialization happens during `ViewDidLoad()`.

### Windows 10 Mobile

`MainPage.MainPage_Loaded()` event triggers the query for items:

```c#
private async void MainPage\_Loaded(object sender, RoutedEventArgs e)
{
    await SaleItemDataService.Instance.Initialize();
    var items = await SaleItemDataService.Instance.GetSaleItems();
    this.saleItemList.ItemsSource = items;
    this.loading.Visibility = Visibility.Collapsed;
    Dialog.ShowRating(this.GoToRate);
}
```

Learn More
----------

-   [Offline Data Sync in Azure Mobile Apps](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-offline-data-sync/)

-   [Android: Enable offline sync](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-android-get-started-offline-data/)

-   [iOS: Enable offline sync](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-ios-get-started-offline-data/)

-   [Xamarin iOS: Enable offline sync](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-xamarin-ios-get-started-offline-data/)

-   [Xamarin Android: Enable offline sync](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-xamarin-ios-get-started-offline-data/)

-   [Windows 8.1: Enable offline sync](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-windows-store-dotnet-get-started-offline-data/)

For more information, please visit <http://azure.com/xamarin>