Use Microsoft Cognitive Services to personalize your app’s responses 
=====================================================================

Overview
--------

Microsoft Cognitive Services (formerly Project Oxford) are a set of APIs, SDKs and services available to developers to make their applications more intelligent, engaging and discoverable. Microsoft Cognitive Services expands on Microsoft’s evolving portfolio of machine learning APIs and enables developers to easily add intelligent features – such as emotion and video detection; facial, speech and vision recognition; and speech and language understanding – into their applications. Our vision is for more personal computing experiences and enhanced productivity aided by systems that increasingly can see, hear, speak, understand and even begin to reason.

Microsoft Cognitive Services let you build apps with powerful algorithms using just a few lines of code. They work across devices and platforms such as iOS, Android, and Windows, keep improving, and are easy to set up.

The Shopping Demo app uses the [Emotion API](https://www.microsoft.com/cognitive-services/en-us/emotion-api) to analyze faces and detect a range of feelings to help rate the app. The app uses the camera to get a photo of the users’s face and calculates a rating for the app based on happiness. The more you smile, the better you rate the app.

<img src="media/CognitiveServices/image1.png" width="566" height="267" />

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

Subscribe to Emotion API
------------------------

You must subscribe to Emotion API and get an API key to use it. So, please follow the steps described [here](https://www.microsoft.com/cognitive-services/en-us/sign-up) and get the key:

<img src="media/CognitiveServices/image2.png" width="190" height="158" />

Place that key on the file [AppSettings.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp/AppSettings.cs):

```c#
public const string EmotionApiKey = "ADD YOUR APP KEY";
```

Add NuGet package
-----------------

Shopping Demo App has already the NuGet package for **Microsoft.ProjectOxford.Emotion**, and is ready to use it:

<img src="media/CognitiveServices/image3.png" width="566" height="249" />

As a shared project, there is a [service](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp/Services/EmotionService.cs) to use in the app.

### Xamarin.Android

[SmileActivity.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.Droid/Activities/SmileActivity.cs):

```c#
using (var memoryStream = new MemoryStream(photoBytes))
{
    var emotionService = new EmotionService();
    var firstFaceEmotion = default(Emotion);

    try
    {
        var emotionList = await emotionService.RecognizeAsync(memoryStream);
        firstFaceEmotion = emotionList.FirstOrDefault();
    }
    catch
    {
        await UserDialogs.Instance.AlertAsync("There was an error analyzing your photo. Please, try again.");
    }
[...]
}
```

We need to get the photo stream and call `RecognizeAsync()` method to get the emotions and see the happiness value.

### Xamarin.iOS

[RatingProcessingViewController.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.iOS/Controllers/RatingProcessingViewController.cs):

```c#
UserDialogs.Instance.ShowLoading("Processing...");

UIImage sendImage = UIImage.FromImage(CaptureImageView.Image.CGImage, 1.0f, UIImageOrientation.Right);

Emotion[] detectedEmotions = await emotionClient.RecognizeAsync(sendImage.AsJPEG().AsStream());
Emotion emotion = detectedEmotions.FirstOrDefault();

UserDialogs.Instance.HideLoading();

if (emotion != null)
{
	SetRating(emotion.Scores.Happiness);
}
```

### Windows 10 Mobile

[Rating.xaml.cs](https://github.com/Microsoft/XamarinAzure_ShoppingDemoApp/blob/master/Shopping.DemoApp.UWP/Pages/Rating.xaml.cs):

```c#
var photoStream = await this.mediaCaptureHelper.TakePhotoAsync();

photoStream = await this.mediaCaptureHelper.RotatePhoto(photoStream);

await this.SetCapturedImage(photoStream);

var emotionService = new EmotionService();

var detectedEmotions = await emotionService.RecognizeAsync(photoStream.AsStream());

Emotion emotion = detectedEmotions.FirstOrDefault();
```

Learn more
----------

[Getting started with Emotion API](https://www.microsoft.com/cognitive-services/en-us/emotion-api/documentation/getstarted)

[Microsoft Cognitive Services](https://www.microsoft.com/cognitive-services/en-us/emotion-api)

For more information, please visit <http://azure.com/xamarin>