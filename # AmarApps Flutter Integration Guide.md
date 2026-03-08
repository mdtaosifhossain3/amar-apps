# AmarApps Flutter Integration Guide

A step-by-step guide to integrating the **AmarApps subscription SDK** into a Flutter application using a WebView bridge — the same approach used in this project.

---

## Overview

AmarApps provides a JavaScript SDK (`appstorebd.js`) hosted at `https://amarapps.com`. Since there is no native Dart/Flutter SDK, the integration works by:

1. Embedding the JS SDK inside an HTML page loaded into a **WebView**
2. Using a **JavaScript channel** (`FlutterBridge`) to pass events (success, error, etc.) from JS → Dart
3. Saving subscription state to **SharedPreferences** upon success

---

## Prerequisites

| Requirement | Version |
|---|---|
| Flutter SDK | ≥ 3.0.0 |
| Dart SDK | ≥ 3.0.0 |
| An AmarApps account | — |

You will need the following credentials from your [AmarApps dashboard](https://amarapps.com):
- **Public Key** — safe for client-side use
- **Client ID** — used to construct the checkout URL

---

## Step 1 — Add Dependencies

In your `pubspec.yaml`, add:

```yaml
dependencies:
  webview_flutter: ^4.13.1
  webview_flutter_android: ^4.10.13
  webview_flutter_wkwebview: ^3.23.7
  shared_preferences: ^2.5.4
```

Then run:

```bash
flutter pub get
```

---

## Step 2 — Android Configuration

In `android/app/src/main/AndroidManifest.xml`, add internet permission:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Also ensure your `minSdkVersion` is at least **20** in `android/app/build.gradle`:

```gradle
android {
    defaultConfig {
        minSdkVersion 20
    }
}
```

---

## Step 3 — Store Your Credentials

Create `lib/utils/constants.dart`:

```dart
class AmarAppsConfig {
  // Base URI for API calls
  static const String baseUri = 'https://amarapps.innoversal.io/api/v1';

  // App credentials — get these from your AmarApps dashboard
  static const String clientId = 'YOUR_CLIENT_ID';
  static const String publicKey = 'YOUR_PUBLIC_KEY';

  // SDK script URL (do not change)
  static const String sdkUrl = 'https://amarapps.com/sdk/v1/appstorebd.js';

  // Used as baseUrl in loadHtmlString() so the SDK page gets a real origin
  // instead of null — this fixes the React Router DOMException in the iframe.
  static const String sdkBaseOrigin = 'https://amarapps.com';

  // Checkout URL for redirect-based flow (fallback)
  static const String checkoutBaseUrl = 'https://amarapps.com/s/$clientId';
}
```

> **Important:** Never store your private/secret key here. The `publicKey` is safe for client-side use.

---

## Step 4 — Create the WebSDK Widget

Create `lib/amarapps_websdk.dart`. This is the core widget that embeds the AmarApps subscription form.

### 4a. Define Enums and Data Classes

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';
import 'package:webview_flutter_android/webview_flutter_android.dart';
import 'package:webview_flutter_wkwebview/webview_flutter_wkwebview.dart';
import 'utils/constants.dart';

enum WebSDKState { loading, ready, submitting, success, error }

/// Options for configuring the AmarApps subscribe element.
class SubscribeOptions {
  final String? phone;
  final String buttonText;
  final String buttonColor;
  final String buttonTextColor;
  final bool hideHeader;
  final bool compact;
  final String theme;  // 'light' or 'dark'
  final String locale; // 'en' or 'bn'
  final Map<String, dynamic>? customData;

  const SubscribeOptions({
    this.phone,
    this.buttonText = 'Subscribe',
    this.buttonColor = '#0071e3',
    this.buttonTextColor = '#ffffff',
    this.hideHeader = false,
    this.compact = false,
    this.theme = 'light',
    this.locale = 'en',
    this.customData,
  });

  Map<String, dynamic> toJson() => {
    'buttonText': buttonText,
    'buttonColor': buttonColor,
    'buttonTextColor': buttonTextColor,
    'hideHeader': hideHeader,
    'compact': compact,
    'theme': theme,
    'locale': locale,
    if (phone != null) 'phone': phone,
    if (customData != null) 'customData': customData,
  };
}

/// Result returned on a successful subscription.
class SubscriptionResult {
  final String subscriberId;
  final String phoneNumber;
  final String status;

  const SubscriptionResult({
    required this.subscriberId,
    required this.phoneNumber,
    required this.status,
  });

  factory SubscriptionResult.fromJson(Map<String, dynamic> json) =>
      SubscriptionResult(
        subscriberId: json['subscriberId']?.toString() ?? '',
        phoneNumber: json['phoneNumber']?.toString() ?? '',
        status: json['status']?.toString() ?? '',
      );
}
```

### 4b. Build the AmarAppsWebSDK Widget

```dart
class AmarAppsWebSDK extends StatefulWidget {
  final SubscribeOptions options;
  final Function(SubscriptionResult result)? onSuccess;
  final Function(String code, String message)? onError;
  final Function(WebSDKState state)? onStateChange;
  final VoidCallback? onExistingSubscription;

  const AmarAppsWebSDK({
    super.key,
    this.options = const SubscribeOptions(),
    this.onSuccess,
    this.onError,
    this.onStateChange,
    this.onExistingSubscription,
  });

  @override
  State<AmarAppsWebSDK> createState() => _AmarAppsWebSDKState();
}

class _AmarAppsWebSDKState extends State<AmarAppsWebSDK> {
  late final WebViewController _controller;
  WebSDKState _sdkState = WebSDKState.loading;
  String? _errorMessage;

  @override
  void initState() {
    super.initState();
    _initWebView();
  }

  void _updateState(WebSDKState s) {
    setState(() => _sdkState = s);
    widget.onStateChange?.call(s);
  }

  /// Builds the HTML that loads and initializes the AmarApps JS SDK.
  String _buildHtml() {
    final optionsJson = jsonEncode(widget.options.toJson());
    return '''<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body { width: 100%; height: 100%; background: transparent; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; padding: 16px; }
    #subscribe-box { width: 100%; }
  </style>
</head>
<body>
  <div id="subscribe-box"><div>Loading...</div></div>

  <script src="${AmarAppsConfig.sdkUrl}"></script>
  <script>
    // Flutter bridge — receives messages from JS and forwards to Dart
    window.sendToFlutter = function(type, data) {
      try {
        if (window.FlutterBridge) {
          FlutterBridge.postMessage(JSON.stringify({ type: type, data: data || {} }));
        }
      } catch(e) {}
    };

    window.onerror = function(msg, url, line, col, err) {
      sendToFlutter('error', { code: 'JS_ERROR', message: msg });
      return false;
    };

    (async function() {
      try {
        if (typeof AppStoreBD === 'undefined') {
          sendToFlutter('error', { code: 'SDK_NOT_LOADED', message: 'AppStoreBD not defined' });
          return;
        }

        const appStore = AppStoreBD('${AmarAppsConfig.publicKey}');
        const subscribe = appStore.elements.create('subscribe', $optionsJson);

        subscribe.on('ready',            function()    { sendToFlutter('ready', {}); });
        subscribe.on('success',          function(d)   { sendToFlutter('success', d); });
        subscribe.on('error',            function(err) { sendToFlutter('error', err); });
        subscribe.on('payment-redirect', function(d)   { sendToFlutter('payment-redirect', d); });

        await subscribe.mount('#subscribe-box');
      } catch(err) {
        sendToFlutter('error', { code: 'MOUNT_ERROR', message: err ? err.message || String(err) : 'Unknown error' });
      }
    })();
  </script>
</body>
</html>''';
  }

  void _initWebView() {
    late final PlatformWebViewControllerCreationParams params;
    if (WebViewPlatform.instance is WebKitWebViewPlatform) {
      params = WebKitWebViewControllerCreationParams(
        allowsInlineMediaPlayback: true,
      );
    } else {
      params = const PlatformWebViewControllerCreationParams();
    }

    _controller = WebViewController.fromPlatformCreationParams(params)
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setBackgroundColor(Colors.transparent)
      ..enableZoom(false)
      ..setNavigationDelegate(
        NavigationDelegate(
          onPageStarted: (_) => _updateState(WebSDKState.loading),
          onWebResourceError: (error) => _handleError('LOAD_ERROR', error.description),
          onNavigationRequest: (_) => NavigationDecision.navigate,
        ),
      )
      ..addJavaScriptChannel(
        'FlutterBridge',
        onMessageReceived: (msg) => _handleMessage(msg.message),
      );

    if (_controller.platform is AndroidWebViewController) {
      AndroidWebViewController.enableDebugging(true);
    }

    // KEY: baseUrl gives the page a real https:// origin so the SDK
    // iframe doesn't see origin=null and React Router doesn't crash.
    _controller.loadHtmlString(
      _buildHtml(),
      baseUrl: AmarAppsConfig.sdkBaseOrigin,
    );
  }

  void _handleMessage(String raw) {
    try {
      final decoded = jsonDecode(raw) as Map<String, dynamic>;
      final type = decoded['type'] as String? ?? '';
      final data = (decoded['data'] as Map<String, dynamic>?) ?? {};

      switch (type) {
        case 'ready':
          _updateState(WebSDKState.ready);
          break;

        case 'success':
          _updateState(WebSDKState.success);
          widget.onSuccess?.call(SubscriptionResult.fromJson(data));
          break;

        case 'error':
          final code = data['code']?.toString() ?? 'UNKNOWN';
          final message = data['message']?.toString() ?? 'Unknown error';

          // Treat "already subscribed" errors as existing subscription
          if (code == 'SUBSCRIBER_EXISTS' ||
              message.contains('already subscribed') ||
              message.contains('active subscription')) {
            widget.onExistingSubscription?.call();
          }

          widget.onError?.call(code, message);
          break;
      }
    } catch (e) {
      debugPrint('AmarAppsWebSDK message error: $e');
    }
  }

  void _handleError(String code, String message) {
    _updateState(WebSDKState.error);
    setState(() => _errorMessage = message);
    widget.onError?.call(code, message);
  }

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        WebViewWidget(controller: _controller),
        if (_sdkState == WebSDKState.loading)
          const Center(child: CircularProgressIndicator()),
        if (_sdkState == WebSDKState.error && _errorMessage != null)
          Positioned(
            bottom: 0, left: 0, right: 0,
            child: Container(
              color: Colors.red.shade50,
              padding: const EdgeInsets.all(12),
              child: Row(
                children: [
                  Icon(Icons.error_outline, color: Colors.red.shade700),
                  const SizedBox(width: 8),
                  Expanded(child: Text(_errorMessage!)),
                  TextButton(
                    onPressed: () {
                      setState(() => _errorMessage = null);
                      _updateState(WebSDKState.loading);
                      _controller.loadHtmlString(
                        _buildHtml(),
                        baseUrl: AmarAppsConfig.sdkBaseOrigin,
                      );
                    },
                    child: const Text('Retry'),
                  ),
                ],
              ),
            ),
          ),
      ],
    );
  }
}
```

---

## Step 5 — Create the Subscription Page

Create `lib/pages/auth/amarapps_subscription_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../../amarapps_websdk.dart';
import '../main_nav_page.dart';

class AmarAppsSubscriptionPage extends StatefulWidget {
  final String? prefilledPhone;
  const AmarAppsSubscriptionPage({super.key, this.prefilledPhone});

  @override
  State<AmarAppsSubscriptionPage> createState() =>
      _AmarAppsSubscriptionPageState();
}

class _AmarAppsSubscriptionPageState extends State<AmarAppsSubscriptionPage> {
  bool _showSuccess = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: _showSuccess
            ? const Center(child: Text('সাবস্ক্রিপশন সফল! 🎉'))
            : SizedBox(
                height: 450,
                child: AmarAppsWebSDK(
                  options: SubscribeOptions(
                    phone: widget.prefilledPhone,
                    buttonText: 'এখনই সাবস্ক্রাইব করুন',
                    buttonColor: '#006B5E',
                    locale: 'bn',
                    theme: Theme.of(context).brightness == Brightness.dark
                        ? 'dark'
                        : 'light',
                  ),
                  onSuccess: (result) async {
                    final prefs = await SharedPreferences.getInstance();
                    await prefs.setBool('IS_SUBSCRIBED', true);
                    if (result.phoneNumber.isNotEmpty) {
                      await prefs.setString('USER_PHONE', result.phoneNumber);
                    }
                    if (result.subscriberId.isNotEmpty) {
                      await prefs.setString(
                          'AMARAPPS_SUBSCRIBER_ID', result.subscriberId);
                    }
                    if (mounted) {
                      setState(() => _showSuccess = true);
                      await Future.delayed(const Duration(seconds: 2));
                      if (mounted) Get.offAll(() => const MainNavPage());
                    }
                  },
                  onError: (code, message) {
                    if (!mounted) return;
                    ScaffoldMessenger.of(context).showSnackBar(
                      SnackBar(content: Text(message)),
                    );
                  },
                  onExistingSubscription: () async {
                    final prefs = await SharedPreferences.getInstance();
                    await prefs.setBool('IS_SUBSCRIBED', true);
                    if (mounted) Get.offAll(() => const MainNavPage());
                  },
                ),
              ),
      ),
    );
  }
}
```

---

## Step 6 — Create the Unsubscribe Page

Create `lib/pages/auth/amarapps_unsubscribe_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

class AmarAppsUnsubscribePage extends StatefulWidget {
  const AmarAppsUnsubscribePage({super.key});

  @override
  State<AmarAppsUnsubscribePage> createState() =>
      _AmarAppsUnsubscribePageState();
}

class _AmarAppsUnsubscribePageState extends State<AmarAppsUnsubscribePage> {
  late final WebViewController _controller;
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setNavigationDelegate(NavigationDelegate(
        onPageStarted: (_) => setState(() => _isLoading = true),
        onPageFinished: (_) => setState(() => _isLoading = false),
      ))
      ..loadRequest(Uri.parse('https://amarapps.com/unsubscribe'));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('আনসাবস্ক্রাইব'), centerTitle: true),
      body: Stack(
        children: [
          WebViewWidget(controller: _controller),
          if (_isLoading) const Center(child: CircularProgressIndicator()),
        ],
      ),
    );
  }
}
```

---

## Step 7 — Navigate to the Subscription Page

From any widget in your app, navigate to the subscription page like this:

```dart
// Basic navigation
Get.to(() => const AmarAppsSubscriptionPage());

// With a pre-filled phone number
Get.to(() => AmarAppsSubscriptionPage(prefilledPhone: '+8801XXXXXXXXX'));
```

To check subscription status on app start (e.g., in a splash screen):

```dart
final prefs = await SharedPreferences.getInstance();
final isSubscribed = prefs.getBool('IS_SUBSCRIBED') ?? false;

if (isSubscribed) {
  Get.offAll(() => const MainNavPage());
} else {
  Get.offAll(() => const AmarAppsSubscriptionPage());
}
```

---

## SharedPreferences Keys Reference

| Key | Type | Description |
|---|---|---|
| `IS_SUBSCRIBED` | `bool` | `true` if the user has an active subscription |
| `USER_PHONE` | `String` | User's phone number from successful subscription |
| `AMARAPPS_SUBSCRIBER_ID` | `String` | Subscriber ID returned by AmarApps on success |

---

## SubscribeOptions Reference

| Property | Type | Default | Description |
|---|---|---|---|
| `phone` | `String?` | `null` | Pre-fill the phone number input |
| `buttonText` | `String` | `'Subscribe'` | Label text on the subscribe button |
| `buttonColor` | `String` | `'#0071e3'` | Button background color (hex) |
| `buttonTextColor` | `String` | `'#ffffff'` | Button text color (hex) |
| `hideHeader` | `bool` | `false` | Hide the SDK form header |
| `compact` | `bool` | `false` | Use compact form layout |
| `theme` | `String` | `'light'` | `'light'` or `'dark'` |
| `locale` | `String` | `'en'` | `'en'` or `'bn'` (Bangla) |
| `customData` | `Map?` | `null` | Any extra metadata to pass through |

---

## SDK Event Callbacks

| Callback | Triggered When |
|---|---|
| `onSuccess(SubscriptionResult)` | User successfully subscribes |
| `onError(String code, String message)` | Any error occurs |
| `onExistingSubscription()` | User is already subscribed (detected from error code) |
| `onStateChange(WebSDKState)` | The WebSDK state changes (loading, ready, success, error) |

---

## Troubleshooting

### `React Router DOMException` / SDK iframe fails to load
**Cause:** The WebView's HTML was loaded without a `baseUrl`, giving the page a `null` origin.  
**Fix:** Always pass `baseUrl: AmarAppsConfig.sdkBaseOrigin` (i.e., `'https://amarapps.com'`) when calling `loadHtmlString()`. This is already handled in the `AmarAppsWebSDK` widget above.

### WebView is blank or stuck on loading
- Check that `INTERNET` permission is set in `AndroidManifest.xml`
- Ensure `minSdkVersion` is at least `20`
- Enable Android WebView debugging: `AndroidWebViewController.enableDebugging(true)`
- Open `chrome://inspect` on your desktop while the app is running to inspect the WebView

### `onSuccess` not triggered after payment
- Payment redirects (e.g. bKash) happen inside the WebView. The `NavigationDecision.navigate` return value in `onNavigationRequest` allows these redirects to complete within the WebView.
- After the payment gateway returns, AmarApps emits a `'success'` event via `sendToFlutter`, which Dart receives through the `FlutterBridge` JS channel.

### User sees "already subscribed" error on a fresh install
- Clear the app's SharedPreferences or check that `IS_SUBSCRIBED` is not stale.
- The `onExistingSubscription` callback handles this gracefully by marking the user as subscribed and navigating forward.

---

## File Structure

```
lib/
├── amarapps_websdk.dart          # Core WebSDK widget (AmarAppsWebSDK, SubscribeOptions, etc.)
├── utils/
│   └── constants.dart            # AmarAppsConfig (keys, URLs)
└── pages/
    └── auth/
        ├── amarapps_subscription_page.dart   # Full-screen subscription page
        └── amarapps_unsubscribe_page.dart    # Unsubscribe page (loads amarapps.com/unsubscribe)
```

---

## Resources

- [AmarApps Website](https://amarapps.com)
- [AmarApps Dashboard](https://amarapps.innoversal.io)
- [webview_flutter package](https://pub.dev/packages/webview_flutter)
- [shared_preferences package](https://pub.dev/packages/shared_preferences)
