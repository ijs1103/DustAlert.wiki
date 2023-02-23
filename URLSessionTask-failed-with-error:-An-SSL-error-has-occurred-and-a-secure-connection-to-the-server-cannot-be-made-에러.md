# 원인

IOS9부터 Apple이 ATS(App Transport Security) 정책의 일환으로 앱의 보안되지 않은 모든 HTTP 트래픽을 비활성화하는 결정을 내렸다. 미세먼지 api는 Http 프로토콜을 사용하고 있는데, 이는 ATS 정책에 어긋나므로 해당 에러가 발생한 것이었다.

# 해결

`info.plist`에 ATS를 비활성화 시키는 코드를 추가한다.

```swift
<key>NSAppTransportSecurity</key>

<dict>

<key>NSAllowsArbitraryLoads</key>

<true/>

</dict>

```