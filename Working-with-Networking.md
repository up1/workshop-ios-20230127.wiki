## Alamorefire

```
private func filterUser(for searchText: String) {
    if searchText.isEmpty {
        return
    }

    let parameters: Parameters = ["q": searchText.lowercased()]

    Alamofire.request("https://api.github.com/search/users", method: .get, parameters: parameters)
        .validate()
        .responseJSON(completionHandler: { [weak self] response in

            switch response.result {
                case .failure(let error):
                print(error)
                return

                default:
                break
            }

            guard let result = response.result.value else {
                print("Failed to get response")
                return
            }

            let jsonObj = JSON(result)
            print(jsonObj)
    })
}
```