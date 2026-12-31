> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/sportwatch-weather-now/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# WeatherNow

WeatherNow is a HarmonyOS SportWatch application that shows the current weather. It uses the Location Kit to get the device’s location and displays weather information such as temperature, weather conditions, and more, directly on your wrist.

# Preview
<div>
<img src="screenshots/output1.png" width="24%" />
<img src="screenshots/output2.png" width="24%" />
<img src="screenshots/output4.png" width="24%" />
<img src="screenshots/output3.png" width="24%" />
</div>

# Use Cases

**Current Weather Display:** Currently, the app simulates weather conditions using example (mock) data.

**Wearable Convenience:** Designed specifically for HarmonyOS SportWatch devices, providing quick and glanceable weather information.

**Developer Learning:** Serves as a practical example for developers to understand weather data display on SportWatch devices and prepare for future Location Kit integration.

# Technology

## Stack

**Languages:** JavaScript
**Frameworks:** HarmonyOS SDK 5.0.0 (API 12)
**Tools:** DevEco Studio
**APIs:** @system.geolocation

## Required Permissions

* ```ohos.permission.LOCATION```

# Directory Structure

```
entry/src/main/
|---js/MainAbility
  |---icons
  |---pages
  |   |---index                  // Splash page (icon only)
  |   |   |---index.hml          // UI layout: only app icon and brief intro
  |   |   |---index.css          // Simple styling: background, icon positioning
  |   |   |---index.js           // Transition logic or auto-redirect to main page after a short delay
  |   
  |   |---main                   // Main menu page
  |   |   |---main.hml           // UI layout: two buttons (Current Weather, Settings or similar)
  |   |   |---main.css           // Styling: button placement, colors
  |   |   |---main.js            // Button click logic and page navigation
  |
  |   |---current                // Current weather page
  |   |   |---current.hml        // UI layout: displays mock weather data
  |   |   |---current.css        // Styling: background, temperature and condition colors
  |   |   |---current.js         // Load mock data and handle page interactions
```


# Constraints and Restrictions

## Supported Device
- Huawei Sport (Lite) Watch GT 4/5/6
- Huawei Sport (Lite) GT4/5 Pro
- Huawei Sport (Lite) Fit 3/4
- Huawei Sport (Lite) D2
- Huawei Sport (Lite) Ultimate

# License

WeatherNow is distributed under the terms of the MIT License.

See the [LICENSE](/LICENSE) for more information.