# RFC for Apple Ads Attribution API

## Introduction

This document outlines the implementation and integration of the Apple Search Ads Attribution API. The goal is to measure and attribute app downloads from Apple Search Ads campaigns, helping to assess the effectiveness of these campaigns.

## Requirements
1. We'll need your help to establish a connection between Apple Connect and our Apple advertising account. Further details can be found in the link [here](https://searchads.apple.com/help/get-started/0012-link-app-store-connect-accounts).
Here's our Apple search campaign group ID for your reference: 7975130. 
2. Apple Ads Attribution API code will need to be added to the app. Please find more information [here](https://searchads.apple.com/help/reporting/0028-apple-ads-attribution-api).

## Goal

The primary goal is to enable attribution tracking for app downloads driven by Apple Search Ads, which will provide valuable insights into the effectiveness of advertising campaigns and keyword performance.

## Apple  Ads Attribution API Requirements

- Apps must be enabled with our attribution code to monitor attribution.
- Attribution applies to iOS customers who have tapped an ad and downloaded the app within 30 days.
- The API supports devices using iOS 14.3 or later.

## AdServices Framework

- The AdServices framework is required for the client-side part of the solution.
- Supports iOS 14.3 and later versions.

```swift
  func callSearchAdAttributionAPI() {
        DispatchQueue.global(qos: .background).async {
            do {
                let attributionToken = try AAAttribution.attributionToken()
                let request = NSMutableURLRequest(url: URL(string: "https://api-adservices.apple.com/api/v1/")!)
                request.httpMethod = "POST"
                request.setValue("text/plain", forHTTPHeaderField: "Content-Type")
                request.httpBody = Data(attributionToken.utf8)
                let task = URLSession.shared.dataTask(with: request as URLRequest) { (data, _, error) in
                    if let error = error {
                        return
                    }
                    do {
                        let result = try JSONSerialization.jsonObject(with: data!, options: .allowFragments) as! [String:Any]
                        if let campaignId = result["campaignId"] as? Int {
                            if campaignId != 1234567890 {
                                // What we are going to do this API result? Waiting for campaig Ads support team for requirement
                            } else {
                                // Handle mock data.
                            }
                        }
                    } catch {
                        print(error)
                    }
                }
                task.resume()
            } catch {
                print("error in attribution token:", error)
            }
        }
    }
``` 
## Attribution Response Payload

The API returns two types of attribution records: standard and detailed.

If ATTrackingManager.AuthorizationStatus is authorized, we will receive a detailed payload; if not, a standard payload will be provided.

### Detailed Payload Example

```json
{
  "attribution": true,
  "orgId": 40669820,
  "campaignId": 542370539,
  "conversionType": "Download",
  "clickDate": "2020-04-08T17:17Z",
  "adGroupId": 542317095,
  "countryOrRegion": "US",
  "keywordId": 87675432,
  "adId": 542317136
}
```

### Standard Payload Example

```json
{
  "attribution": true,
  "orgId": 40669820,
  "campaignId": 542370539,
  "conversionType": "Download",
  "adGroupId": 542317095,
  "countryOrRegion": "US",
  "keywordId": 87675432,
  "adId": 542317136
}
```

### Attribution Payload Descriptions

| Field            | Data Type | Description |
| ---------------- | --------- | ----------- |
| attribution      | Boolean   | Indicates if the user clicked an Apple Search Ads impression up to 30 days before downloading. |
| orgId            | Integer   | Identifier of the organization owning the campaign. |
| campaignId       | Integer   | Unique identifier for the campaign. |
| conversionType   | String    | Type of conversion (Download/Redownload). |
| clickDate        | Date/Time | Date and time of the ad click (detailed response only). |
| adGroupId        | Integer   | Identifier for the ad group. |
| countryOrRegion  | String    | Country or region for the campaign. |
| keywordId        | Integer   | Identifier for the keyword. |
| adId             | Integer   | Identifier for the ad-object assignment relationship. |

## Backend APIs for Ads Campaign

Using the results obtained from the Ads Attribution API, we can utilize the following Backend APIs to understand which Keywords and Ads Campaigns are leading to user downloads.

1. **Get User ACL**: Fetches roles and organizations accessible to the API.
   - `GET https://api.searchads.apple.com/api/v4/acls`
2. **Get Campaign-Level Reports**: Fetches campaign reports.
   - `POST https://api.searchads.apple.com/api/v4/reports/campaigns`
3. **Get Ad Group-Level Reports**: Fetches ad group reports within a campaign.
   - `POST https://api.searchads.apple.com/api/v4/reports/campaigns/{campaignId}/adgroups`
4. **Get Keyword-Level Reports**: Fetches reports for targeting keywords within a campaign.
   - `POST https://api.searchads.apple.com/api/v4/reports/campaigns/{campaignId}/keywords`
5. **Get Ad-Level Reports**: Fetches ad performance data within a campaign.
   - `POST https://api.searchads.apple.com/api/v4/reports/campaigns/{campaignId}/ads`

## Recommended Implementation where we can call this API?

Note: We are waiting for the support team to provide the requirements for how we should handle the results from the Ads Attribution API.

1. **App Launch**: Invoke the API in `AppDelegate`'s `didFinishLaunchingWithOptions`. Use a flag to ensure the API is called only once in background thread.


2. **Pre-Login Call**: Invoke the API before the login process and pass the results to the login API. this way we can send the response getting from Apple Ads Attribution API in login API.


3. **App Transparency Tracking**: Call the API on the AppTransparency screen when users accept ATT tracking. benefit of calling here  is  we can get Detailed Payload with "clickDate". 

As our motivation is to get track only downloads. it's better to call this in first time in App Launch

---
