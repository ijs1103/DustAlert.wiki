# 원인

원시 타입 `Int, Double, String`은 아카아빙, 언아카이빙이 내부적으로 `UserDefaults`를 사용할 때 적용이 되어서 바로 사용 가능하지만 구조체 의 경우 아카이빙, 언아카이빙 작업이 별도로 필요하다. 구조체를 별도의 처리하지 않고 바로 UserDefaults에 저장하려고 해서 발생한 에러입니다.

# 해결

1. 아카이빙, 언아카이빙을 위해서 UserDefaults를 사용할 struct에 Codable 프로토콜 준수

2. 저장:  JSONEncoder를 이용하여 객체를 아카이빙. 객체를 Memory, Disk에 저장할 수 있는 Data형으로 변환 후 변환된 Data형으로 UserDefaults에 저장.

```swift
func setMyZoneToDB(dust myZoneDust: Dust) {
        let userDefaults = UserDefaults.standard
        if let encoded = try? JSONEncoder().encode(myZoneDust) {
            userDefaults.set(encoded, forKey: Const.Id.myZoneDust)
        }
 }
```

3. 로드: JSONDecoder를 이용 언아카이빙하여 로드

```swift
func getMyZoneDustFromDB() -> Dust? {
        let userDefaults = UserDefaults.standard
        if let myZoneDust = userDefaults.object(forKey: Const.Id.myZoneDust) as? Data {
            if let decoded = try? JSONDecoder().decode(Dust.self, from: myZoneDust) {
               return decoded
            }
        }
        return nil
 }
```