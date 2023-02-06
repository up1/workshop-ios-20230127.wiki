# Pass data between ViewController
* Seque
* Delegation pattern
* Closure
* Notification Center
* Singleton


## 1. Seque

Sender
```
@IBAction func onClickLogin(_ sender: UIButton) {
        print(usernameTxt!.text!)
        performSegue(withIdentifier: "gotoSecondPage", sender: self)
    }
    
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "gotoSecondPage" {
            let destVC = segue.destination as? SecondViewController
            // TODO send data to next page
            destVC?.name = ""
            destVC?.count = 0
        }
    }
```

Receiver
```
class SecondViewController: UIViewController {
    
    var name : String = ""
    var count : Int = 0

    override func viewDidLoad() {
        super.viewDidLoad()

        // TODO
    }
```

## 2. Delegate pattern

Delegate protocol
```
protocol ChooseDelegate : AnyObject {
   func genderChoosen( gender: String)
}
```

Sender
```
class ViewController: UIViewController, ChooseDelegate {
    
    @IBAction func onPressDelete(_ sender: Any) {

        if let vc = storyboard?.instantiateViewController(
               withIdentifier: "choose_gender") as? ChooseViewController {

                    vc.delegate = self
                    self.navigationController?.pushViewController(vc, animated: true)

                }
    }
    
    func genderChoosen(gender: String) {
        print("Choosen gender = " + gender)
    }
    
}
```

Receiver
```
class ChooseViewController: UIViewController {
    
    weak var delegate: ChooseDelegate?

    @IBAction func pressGenderButton(_ sender: Any) {
        
        delegate?.genderChoosen(gender: "Female")
        
        
        // Return to previous VC
        navigationController?.popViewController(animated: true)
        dismiss(animated: true, completion: nil)
    }

}
```

## 3. Closure

Sender
```
class ViewController: UIViewController {

    
    @IBAction func onPressDelete(_ sender: Any) { 
 
        vc.change = setGender

    }
    
    func setGender(gender: String) {
        print("Set gender = " + gender)
    }
```

Receiver
```
class ChooseViewController: UIViewController {
    
    var change : ((String) -> Void)?
    
    @IBAction func pressGenderButton(_ sender: Any) {
        navigationController?.popViewController(animated: true)

        dismiss(animated: true, completion: {
            self.change!("XXX")
        })

    } 

}
```

## 4. Notification Center

Observer
```
class ViewController: UIViewController {
   
    override func viewDidLoad() {
        super.viewDidLoad()
        NotificationCenter.default.addObserver(self, 
selector: #selector(didReceiveData(_:)), 
name: Notification.Name("DataNotification"), object: nil)
    }

    @objc func didReceiveData(_ notification: Notification) {
        if let data = notification.userInfo?["data"] as? String {
            setGender(gender: data)
        }
    }
    
    deinit {
        NotificationCenter.default.removeObserver(self)
    } 

}
```

Producer/Sender
```
class ChooseViewController: UIViewController {
    
    @IBAction func pressGenderButton(_ sender: Any) {
        
        let data = "Some data"
        NotificationCenter.default.post(name: Notification.Name("DataNotification"), 
             object: nil, userInfo: ["data": data])
        
    }

}
```

## 5. Singleton pattern
```
class MySharedData {

    static let instance = MySharedData()
    
    // Private constructor
    private init(){
        
    }
    
    // Global variables and function
    var isOpen = true
    
    func getDataByKey(key: String) -> String {
        return ""
    }
}
```
