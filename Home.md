Integrate Zendesk through pod 'zdcchat', '~ > 1.4.7'

Encountered while submitting for Apple review

ITMS-90809: Deprecated API Usage - New apps that use UIWebView are no longer accepted. Instead, use WKWebView for improved security and reliability. Learn more (https://developer.apple.com/documentation/uikit/uiwebview).

Audit failed

/Users/sunny/Desktop/KangBoCoin 2020-05-12 16-12-58/result/ZDCJSWidgetIO.h:

7 #import "NSObject.h"

Eight

9: #import "UIWebViewDelegate.h"

10 #import "ZDCChatIO.h"

Eleven

12: @class NSString, NSTimer, UIWebView, ZDCReachability;

Thirteen

14: @interface ZDCJSWidgetIO : NSObject <UIWebViewDelegate, ZDCChatIO>

15 {

16 _Bool _buttonClickedSent;

..

18 ZDCReachability *_reachability;

19 id <ZDCWebIODelegate> _webIODelegate;

20: UIWebView *_webview;

21 NSString *_userAgent;

22 NSString *_connectionString;

..

31 @property(retain, nonatomic) NSString *connectionString; // @synthesize connectionString=_connectionString;

32 @property(retain, nonatomic) NSString *userAgent; // @synthesize userAgent=_userAgent;

33: @property(retain, nonatomic) UIWebView *webview; // @synthesize webview=_webview;

34 @property(nonatomic) __weak id <ZDCWebIODelegate> webIODelegate; // @synthesize webIODelegate=_webIODelegate;

35 @property(retain, nonatomic) ZDCReachability *reachability; // @synthesize reachability=_reachability;



/Users/sunny/Desktop/KangBoCoin 2020-05-12 16-12-58/result/ZDCWebViewer.h:

7 #import "UIViewController.h"

Eight

9: #import "UIWebViewDelegate.h"

Ten

11: @class NSString, UIActivityIndicatorView, UIWebView;

Twelve

13: @interface ZDCWebViewer : UIViewController <UIWebViewDelegate>

14 {

15 NSString *_url;

16: UIWebView *_webView;

17 UIActivityIndicatorView *_spinner;

18 }

Nineteen

20 @property(retain, nonatomic) UIActivityIndicatorView *spinner; // @synthesize spinner=_spinner;

21: @property(retain, nonatomic) UIWebView *webView; // @synthesize webView=_webView;

22 @property(retain, nonatomic) NSString *url; // @synthesize url=_url;

23 - (void).cxx_destruct;