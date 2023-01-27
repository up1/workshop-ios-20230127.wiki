# Pass data between ViewController
* Seque
* Notification Center
* Singleton
* Delegation pattern
* Closure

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