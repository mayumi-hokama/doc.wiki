# webView関連

#### SFSafariViewController
 - iOS9から導入されたSafariのviewcontroller

 ```
  -(void)openWebView:(NSDictionary *)options {

     float os = [[[UIDevice currentDevice] systemVersion] floatValue];
     if (os >= 9.0f) {
         // SFSafariViewController で Apple のページを表示
         SFSafariViewController *safariViewController = [[SFSafariViewController alloc] initWithURL:[NSURL URLWithString:self.url]];
         [safariViewController setModalTransitionStyle:UIModalTransitionStyleCrossDissolve]; // 遷移のアニメーションを変える
         [safariViewController setDelegate:self];

         [self presentViewController:safariViewController
                            animated:YES
                          completion:nil];

     } else {
         [self performSegueWithIdentifier:@"CPWebViewController" options:options];
     }
 }
 // DONEをタッチしたら呼ばれる（閉じたら呼ばれる）
  - (void)safariViewControllerDidFinish:(SFSafariViewController *)controller {
     NSLog(@"--- safariViewControllerDidFinish ---");     
 }
 ```
 
