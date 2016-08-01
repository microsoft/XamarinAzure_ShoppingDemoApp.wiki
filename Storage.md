Store your app data in the cloud with Azure Storage
===================================================

Overview
--------

[Azure Storage](https://azure.microsoft.com/en-us/documentation/articles/storage-introduction/) is massively scalable, and accessible from anywhere and from any device – whether your users are online or off. Whether its images, photos, documents, or customer records – in the cloud or on premises – Azure makes it simple to create or integrate the right kind of storage for the task.

Azure Storage offers a set of storage services for all your business needs. Choose from [Blob storage](https://azure.microsoft.com/en-us/services/storage/blobs/) (object storage) for unstructured data, [File storage](https://azure.microsoft.com/en-us/services/storage/files/) for SMB-based cloud file shares, [Table storage](https://azure.microsoft.com/en-us/services/storage/tables/) for NoSQL data, [Queue storage](https://azure.microsoft.com/en-us/services/storage/queues/) to reliably store messages, and [Premium Storage](https://azure.microsoft.com/en-us/services/storage/premium-storage/) for high-performance, low-latency block storage for I/O-intensive workloads running in Azure Virtual Machines.

The Shopping Demo App relies in SQL Server for storing items (title, description, price, etc.), and uses Blob storage to store item photos. Blob storage is then connected to Azure’s Mobile App, which enables the offline file sync scenario: items can be added offline and are automatically synced when the connection is back.

<img src="media/Storage/image1.png" width="493" height="266" />

This tutorial will show you how to set up Azure Storage and support offline file sync in the Shopping Demo App.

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

Create a storage account
------------------------

Create a storage account by following the tutorial [Create an Azure Storage Account](https://azure.microsoft.com/en-us/documentation/articles/storage-create-storage-account/#create-a-storage-account).

In the Azure Portal, navigate to your newly created storage account and click the **Keys** icon. Copy the **Primary Connection String.**

<img src="media/Storage/image2.png" width="566" height="387" />

Navigate to your mobile app backend. Under **All Settings -&gt; Application Settings -&gt; Connection Strings,** create a new key named **MS\_AzureStorageAccountConnectionString** and use the value copied from your storage account. Use **Custom** as the key type.

<img src="media/Storage/image3.png" width="566" height="76" />

You can use Azure Storage in your app backend now.

Add a storage controller to the server
--------------------------------------

Finally, you need to allow your backend to respond to client requests by adding a storage controller to your server.

The code related to the storage controller in Shopping Demo App can be found in [SaleItemStorageController](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Xamarin.Azure.Backend/Controllers/SaleItemStorageController.cs) class.

Please take a look at the tutorial [Add a storage controller to the server](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-xamarin-forms-blob-storage/#add-a-storage-controller-to-the-server) for more details.

Learn more
----------

[About Azure storage accounts](https://azure.microsoft.com/en-us/documentation/articles/storage-create-storage-account/#create-a-storage-account)

[Connect to Azure Storage in your app](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-xamarin-forms-blob-storage/)

[Azure Storage documentation](https://azure.microsoft.com/en-us/documentation/services/storage/)

[Download Storage Explorer](http://storageexplorer.com/)

For more information, please visit <http://azure.com/xamarin>
