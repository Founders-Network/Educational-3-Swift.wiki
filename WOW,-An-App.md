# Now Let's Build Our App!

This tutorial well serve to better explain the code used in the working files you downloaded earlier. 

Once we have attended to the housekeeping we can get begin to create our very simple yet fun app. 
You do not have to worry too much about this initial part of the code. It simply works to initialize the View Controller, and you can usually just copy and paste it, making minor changes depending on your app's needs.  

```swift
import UIKit

class ViewController: UIViewController {
    
    required init(coder aDecoder: NSCoder)
    {
        super.init(coder: aDecoder)
    }
    
    override init(nibName nibNameOrNil: String?, bundle nibBundleOrNil: NSBundle?) {
        super.init(nibName: nibNameOrNil, bundle: nibBundleOrNil)
        // Here you can init your properties
    }
```


***


First we create a variable of type integer called "score" that is initialized to a value of 0 and that will keep a track of the user's score. 

```swift
var score : Int = 0
```

***

In the next block of code, we are creating five button variables on the user interface:
    
```swift
    @IBOutlet weak var button1: UIButton!
    @IBOutlet weak var button2: UIButton!
    @IBOutlet weak var button3: UIButton!
    @IBOutlet weak var button4: UIButton!
    @IBOutlet weak var circle: UIButton!
```


***

Next, we create a label on the user interface to display the scores:

```swift
    @IBOutlet weak var scoreLabel: UILabel!
```

***

We then override the viewDidLoad() function so that when the screen screen or view initially appears, buttons 1, 2, 3 and 4 are all enabled. 

```swift
override func viewDidLoad() {
        super.viewDidLoad()
        button1.enabled = true
        button2.enabled = true
        button3.enabled = true
        button4.enabled = true
```

***

We want our app to have some real functionality don't we? So lets make a function!  
We have created below a generic function, indicated by the placeholder T enclosed in angled brackets, called shuffleArray. This function can have as its input an array of any data type and will return an array of the same data type as the input.  

This function iterates through each index in the array, and each time it generates a random value that is stored in the variable randomIndex,stored in the original array index is then swapped with the value stored at the randomIndex of the array, it is through this way that the array is eventually shuffled. 

```swift
func shuffleArray<T>(var array: [T]) -> [T] {
        for index in Array(0..<array.count) {
            let randomIndex = Int(arc4random_uniform(UInt32(index)))
            (array[index], array[randomIndex]) = (array[randomIndex], array[index])
        }
        return array
    }
```

***

In this function we begin by setting the colors of the variables blue, orange, pink and green, by adjusting the composition of the primary colors that it is composed of. Note that alpha is simple the opacity, measured on a scale from 0 to 1.  


```swift    
    func randomBasicColors() {
        let blue = UIColor(red: 0x66/255, green: 0x99/255, blue: 0xff/255, alpha: 1.0)
        let orange = UIColor(red: 0xff/255, green: 0xcc/255, blue: 0x66/255, alpha: 1.0)
        let pink = UIColor(red: 0xff/255, green: 0x99/255, blue: 0x99/255, alpha: 1.0)
        let green = UIColor(red: 0x75/255, green: 0xff/255, blue: 0xa3/255, alpha: 1.0)

//An array called basicColors is created, composed of the colors created above. 
        var basicColors = [blue, orange, pink, green]

//An array called randomNumber is created   
        var randomNumber = [-1, 0, 1, 2, 3]
//The shuffleArray() function previously created above is invoked on the randomNumber array created,   
//so that it's values becomes shuffled. 
        randomNumber = shuffleArray(randomNumber)

//Next we set the backgroundColor of the circle label we had previously created to a random color. 
        
        circle.backgroundColor = basicColors[randomNumber[0]]
    
//Next we shuffle the colors in the basicColors array we have previously created.     
        
        basicColors = shuffleArray(basicColors)

//The backgroundColor of buttons 1,2,3 and 4 are assigned a color from various indices in the now shuffled basicColors
//array.
        button1.backgroundColor = basicColors[0]
        button2.backgroundColor = basicColors[1]
        button3.backgroundColor = basicColors[2]
        button4.backgroundColor = basicColors[3]
    }
```

***

Next we create a simple function to update the score, so that each time this function is called the score variable is incremented by a value of 1 and the scoreLabel will display that value. 
```swift
 func updateScore() {
        score++
        self.scoreLabel.text = "score: \(score)"
    }
```

***

Here is where we implement the rules!
@IBAction allows you to connect the source code to user interface objects that we have previously created. The sender is the object that called the action, and this case, the sender can be any of the objects we previously created.  For this function rightly named b1action, if button1 once receives the action and backgroundColor of button1 matches the backgroundColor that appears on the circle button, the randomBasicColors function will fist be called to change the colors of the buttons. And then the user's score will be updated. Similar functions are then created for buttons 2, 3 and 4. 

```swift
    @IBAction func b1action(sender: AnyObject) {
        if circle.backgroundColor == button1.backgroundColor {
            randomBasicColors()
            updateScore()
        }

    }
    @IBAction func b2action(sender: AnyObject) {
        if circle.backgroundColor == button2.backgroundColor {
            randomBasicColors()
            updateScore()
        }
    }
    @IBAction func b3action(sender: AnyObject) {
        if circle.backgroundColor == button3.backgroundColor {
            randomBasicColors()
            updateScore()
        }
    }
    @IBAction func b4action(sender: AnyObject) {
        if circle.backgroundColor == button4.backgroundColor {
            randomBasicColors()
            updateScore()
        }
    }
```

***