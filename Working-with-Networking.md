## Alamorefire and Moya

Podfile
```
pod 'Moya', '~> 15.0'  
pod 'SwiftyJSON', '~> 4.0'
pod 'Moya/RxSwift', '~> 15.0'
pod 'Moya/ReactiveSwift', '~> 15.0'
```

MyAPI
```
import Alamofire
import SwiftyJSON
import Moya
import RxSwift

class MyAPI {
    func fetchUsers() {
        print("Fetch")
        
        AF.request("https://jsonplaceholder.typicode.com/photos?_limit=5")
            .validate()
            .responseJSON { response in
                switch response.result {
                case .success(let value):
                    print("JSON: \(value)")
                case .failure(let error):
                    print("Error: \(error)")
                }
            }
      }
    
    func fetchUsersWithMoya(){
        let provider = MoyaProvider<MyService>()
        provider.request(.photos(limit: 5)) { result in
            switch result {
            case let .success(response):
                let json = JSON(response.data)
                print("JSON: \(json)")
            case let .failure(error):
                print("Error: \(error)")
            }
        }
    }
    
    func fetchUsersWithMoyaRx(){
        let provider = MoyaProvider<MyService>()
        provider.rx.requestWithProgress(.photos(limit: 5))
            .subscribe { event in
            switch event {
            case .next(let progressResponse):
                if let response = progressResponse.response {
                    let json = JSON(response.data)
                    print("JSON: \(json)")
                } else {
                    print("Progress: \(progressResponse.progress)")
                }
            case .error(let error):
                // handle the error
                print("Error: \(error)")
            default:
                break
            }
        }
    }
}

enum MyService {
    case photos(limit: Int)
}

extension MyService: TargetType {
    var baseURL: URL {
        return URL(string: "https://jsonplaceholder.typicode.com")!
    }
    
    var path: String {
        switch self {
        case .photos:
            return "/photos"
        }
    }
    
    var method: Moya.Method {
        return .get
    }
    
    var sampleData: Data {
        return Data()
    }
    
    var task: Task {
        switch self {
        case let .photos(limit):
            return .requestParameters(parameters: ["_limit": limit], encoding: URLEncoding.queryString)
        }
    }
    
    var headers: [String : String]? {
        return ["Content-type": "application/json"]
    }
}

```

## SSL Pinning
* [Apple :: Identity Pinning: How to configure server certificates for your app](https://developer.apple.com/news/?id=g9ejcf8y)

Info.plist
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        ...
        <key>NSAppTransportSecurity</key>
        <dict>
            <key>NSAllowsArbitraryLoads</key>
            <false/>
            <key>NSPinnedDomains</key>
            <dict>
                <key>jsonplaceholder.typicode.com</key>
                <dict>
                    <key>NSIncludesSubdomains</key>
                    <true/>
                    <key>NSPinnedLeafIdentities</key>
                    <array>
                        <dict>
                            <key>SPKI-SHA256-BASE64</key>
                            <string>XlCPXC6IrttTF9Y1887kS+efCCf3uFjHW6D1TUI9f+Q=</string>
                        </dict>
                    </array>
                </dict>
            </dict>
        </dict>
    </dict>
</plist>
```

Test Connection
```
$openssl s_client -connect jsonplaceholder.typicode.com:443 -servername jsonplaceholder.typicode.com -showcerts
```

Generate SPKI-SHA256-BASE64 
```
$openssl s_client -showcerts -servername jsonplaceholder.typicode.com -connect jsonplaceholder.typicode.com:443 </dev/null 2>/dev/null|openssl x509 -outform PEM | openssl x509 -inform pem -noout -outform pem -pubkey | openssl pkey -pubin -inform pem -outform der | openssl dgst -sha256 
-binary | openssl enc -base64
```

### Reference Webisites
* https://github.com/MarcoEidinger/TestingNSPinnedDomains