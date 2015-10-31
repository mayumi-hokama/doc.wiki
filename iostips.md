# Tips
#### ATSについて
ATSを無効にし、一部ドメインは有効にする方法。

```
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
  <key>NSExceptionDomains</key>
  <dict>
    <key>api.choiplus.com</key>
    <dict>
      <key>NSIncludesSubdomains</key>
      <true/>
      <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
      <false/>
    </dict>
  </dict>
</dict>
```
実際のplistです。
![実際のplistはこちら](https://github.com/mayumi-hokama/doc/wiki/images/plist.png)
