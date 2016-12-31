
	//
//  KeyboardViewController.swift
//  CustomKeyboard
//  Created by David Hayden on 11/23/2014
// With help from tutorial
//  by Tope Abayomi on 19/09/2014
//  Copyright (c) 2014 App Design Vault.
//  Copyright (c) 2014 Interactive Ergonomics
// All rights reserved.
//

import UIKit



class KeyboardViewController: UIInputViewController  {
    var capsOn = false
   
    
    
    @IBOutlet var nextKeyboardButton: UIButton!
    
    
    override func updateViewConstraints() {
        super.updateViewConstraints()
        
        // Add custom view sizing constraints here
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
      
        
        let screenSize: CGRect = UIScreen.mainScreen().bounds
        var iLookPad:Int?
        iLookPad = 2048
        let screenWidth = screenSize.width
        let screenHeight = screenSize.height
     

               if let screenCheck = iLookPad.self {
            switch screenCheck{
            case 2048:
                let buttonTitles1 = ["a", "e", "i",  "", "", "+", "␛" , "-","", "", "o", "u", "y"]
                let buttonTitles2 = ["b", "f", "j", "", "",  "1", "2", "3", "", "", "p", "v", "⌫"]
                let buttonTitles3 = ["c", "g", "k", "", "", "4", "5", "6", "" , "","r", "w", "⏎"]
                let buttonTitles4 = ["d", "h", "l","","","7","8","9","","","s", "x", "z"]
                let buttonTitles5 = ["w.", "n", "m", "", "", "*", "0", "/", "" , "","t", "q", ".c"]
                let buttonTitles6 = ["🌐", "¤", "␠", ",","", "@", "!", "\"","😏","","》",".", "'", "?"]
                var row1 = createRowOfButtons(buttonTitles1)
                var row2 = createRowOfButtons(buttonTitles2)
                var row3 = createRowOfButtons(buttonTitles3)
                var row4 = createRowOfButtons(buttonTitles4)
                var row5 = createRowOfButtons(buttonTitles5)
                var row6 = createRowOfButtons(buttonTitles6)
                
                
                
                self.view.addSubview(row1)
                self.view.addSubview(row2)
                self.view.addSubview(row3)
                self.view.addSubview(row4)
                self.view.addSubview(row5)
                self.view.addSubview(row6)
                
                
                row1.setTranslatesAutoresizingMaskIntoConstraints(false)
                row2.setTranslatesAutoresizingMaskIntoConstraints(false)
                row3.setTranslatesAutoresizingMaskIntoConstraints(false)
                row4.setTranslatesAutoresizingMaskIntoConstraints(false)
                row5.setTranslatesAutoresizingMaskIntoConstraints(false)
                row6.setTranslatesAutoresizingMaskIntoConstraints(false)
                
                
                
                addConstraintsToInputView(self.view, rowViews: [row1, row2, row3, row4, row5, row6,])

            default:
                
                let buttonTitles1 = ["a", "e", "i", "+","␛", "-", "o", "u", "y"]
                let buttonTitles2 = ["b", "f", "j", "1", "2", "3", "p", "v", "⌫"]
                let buttonTitles3 = ["c", "g", "k", "4", "5", "6", "r", "w", "⏎"]
                let buttonTitles4 = ["d", "h", "l","7","8","9","s", "x", "z"]
                let buttonTitles5 = ["w.", "n", "m",  "*", "0", "/", "t", "q", ".c"]
                let buttonTitles6 = ["🌐", "¤", "␠", ",", "@", "!", "\"","😏","》",".", "'", "?"]
                var row1 = createRowOfButtons(buttonTitles1)
                var row2 = createRowOfButtons(buttonTitles2)
                var row3 = createRowOfButtons(buttonTitles3)
                var row4 = createRowOfButtons(buttonTitles4)
                var row5 = createRowOfButtons(buttonTitles5)
                var row6 = createRowOfButtons(buttonTitles6)
                
                
                
                self.view.addSubview(row1)
                self.view.addSubview(row2)
                self.view.addSubview(row3)
                self.view.addSubview(row4)
                self.view.addSubview(row5)
                self.view.addSubview(row6)
                
                
                row1.setTranslatesAutoresizingMaskIntoConstraints(false)
                row2.setTranslatesAutoresizingMaskIntoConstraints(false)
                row3.setTranslatesAutoresizingMaskIntoConstraints(false)
                row4.setTranslatesAutoresizingMaskIntoConstraints(false)
                row5.setTranslatesAutoresizingMaskIntoConstraints(false)
                row6.setTranslatesAutoresizingMaskIntoConstraints(false)
                
                
                
                addConstraintsToInputView(self.view, rowViews: [row1, row2, row3, row4, row5, row6,])

            }
        }
        
       
        
        
    }
    
   
   
  
    func buttonAction(button: UIButton!)
    {
        
        
        capsOn = !capsOn
        
   
            
        

    
    }
    
    
    func nextKeyboard(button: UIButton!)
    {
        
        self.nextKeyboardButton = UIButton.buttonWithType(.System) as UIButton
        
        self.nextKeyboardButton.sizeToFit()
        self.nextKeyboardButton.setTranslatesAutoresizingMaskIntoConstraints(false)
        
        self.nextKeyboardButton.addTarget(self, action: "advanceToNextInputMode", forControlEvents: .TouchUpInside)
        
        self.view.addSubview(self.nextKeyboardButton)
        
        var nextKeyboardButtonLeftSideConstraint = NSLayoutConstraint(item: self.nextKeyboardButton, attribute: .Left, relatedBy: .Equal, toItem: self.view, attribute: .Left, multiplier: 1.0, constant: 0.0)
        var nextKeyboardButtonBottomConstraint = NSLayoutConstraint(item: self.nextKeyboardButton, attribute: .Bottom, relatedBy: .Equal, toItem: self.view, attribute: .Bottom, multiplier: 1.0, constant: 0.0)
        self.view.addConstraints([nextKeyboardButtonLeftSideConstraint, nextKeyboardButtonBottomConstraint])
    }
    
    
    
    
    func createRowOfButtons(buttonTitles: [NSString]) -> UIView {
        
        var buttons = [UIButton]()
        var keyboardRowView = UIView (frame: CGRectMake(0, 0, 320, 50))
        
        for buttonTitle in buttonTitles{
            
            let button = createButtonWithTitle(buttonTitle)
            buttons.append(button)
            
            keyboardRowView.addSubview(button)
            
            
            
            
        }
        
        addIndividualButtonConstraints(buttons, mainView: keyboardRowView)
        
        return keyboardRowView
    }
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated
    }
    
    override func textWillChange(textInput: UITextInput) {
        // The app is about to change the document's contents. Perform any preparation here.
    }
    
    override func textDidChange(textInput: UITextInput) {
        // The app has just changed the document's contents, the document context has been updated.
        
        var textColor: UIColor
        var proxy = self.textDocumentProxy as UITextDocumentProxy
        if proxy.keyboardAppearance == UIKeyboardAppearance.Dark {
            textColor = UIColor.blackColor()
        } else {
            textColor = UIColor.whiteColor()
        }
    }
    
    
    
    func createButtonWithTitle(title: String) -> UIButton {
        
        let button = UIButton.buttonWithType(.System) as UIButton
        button.frame = CGRectMake(0, 0, 10, 10)
        button.setTitle(title, forState: .Normal)
        button.sizeToFit()
        button.titleLabel?.font = UIFont.systemFontOfSize(25)
        button.layer.cornerRadius = 0.25 * button.bounds.size.width
        button.setTranslatesAutoresizingMaskIntoConstraints(false)
        
        
        button.backgroundColor = UIColor.blackColor()
        button.setTitleColor(UIColor.whiteColor(), forState: .Normal)
        
        
      
        
        if let title = button.titleForState(.Normal) {
            switch title {
            case "" :
                button.hidden = true
                
                
            case "🌐":
                
                
                button.addTarget(self, action: "advanceToNextInputMode:", forControlEvents: .TouchUpInside)
                //button.setImage(UIImage(named:"globe2.png"), forState: .Normal)
            //    button.setTitle("🌐", forState: UIControlState.Normal)
                
            case "¤":
                button.addTarget(self, action: "buttonAction:", forControlEvents: .TouchUpInside)
                
                
            default :
                button.addTarget(self, action: "didTapButton:", forControlEvents: .TouchUpInside)
                button.addTarget(self, action: "ballOut:", forControlEvents: .TouchDown)
                
                
                
            }
        }
        
        
        
        return button
    }
    
    
    
    func didTapButton(sender: AnyObject?) {
        
        

        let button = sender as UIButton
        var proxy = textDocumentProxy as UITextDocumentProxy
  
        var textColor: UIColor
        var newproxy = self.textDocumentProxy as UITextDocumentProxy
        if newproxy.keyboardAppearance == UIKeyboardAppearance.Dark {
            textColor = UIColor.blackColor()
        } else {
            textColor = UIColor.whiteColor()
        }

        
        button.layer.cornerRadius = 0.10 * button.bounds.size.width
        
        
        if let title = button.titleForState(.Normal) {
            switch title {
            case "⌫" :
                proxy.deleteBackward()
           case "⏎":
                proxy.insertText("\n")
            case ",":
                proxy.insertText(", ")
            case "␠" :
                proxy.insertText(" ")
            case "w." :
                proxy.insertText("www.")
                capsOn=false
               
            case ".c" :
                proxy.insertText(".com")
            case "." :
                proxy.insertText(".")
            case "␛" :
                self.dismissKeyboard()
            case "》" :
                capsOn=true
             proxy.insertText(". ")
            case "!" :
                capsOn=true
              
                proxy.insertText("! ")
            case "?" :
                capsOn=true
               
                proxy.insertText("? ")
            case "¤":
                capsOn = true
                                button.layer.cornerRadius = 0.50  * button.bounds.size.width
               // button.addTarget(self, action: "buttonAction:", forControlEvents: .TouchUpInside)
            

                    
               
                
                
                
                
            default :
                if capsOn {
                    
                    proxy.insertText(title.capitalizedString)
                    
                    capsOn=false
      
                } else {
                    
                    proxy.insertText(title.lowercaseString)
              
                    
                    
                }
                
                
            }
        }
    }
    
    
    
    
    
    func addIndividualButtonConstraints(buttons: [UIButton], mainView: UIView){
        
        for (index, button) in enumerate(buttons) {
            
            var topConstraint = NSLayoutConstraint(item: button, attribute: .Top, relatedBy: .Equal, toItem: mainView, attribute: .Top, multiplier: 1.0, constant: 1)
            
            var bottomConstraint = NSLayoutConstraint(item: button, attribute: .Bottom, relatedBy: .Equal, toItem: mainView, attribute: .Bottom, multiplier: 1.0, constant: -1)
            
            var rightConstraint : NSLayoutConstraint!
            
            if index == buttons.count - 1 {
                
                rightConstraint = NSLayoutConstraint(item: button, attribute: .Right, relatedBy: .Equal, toItem: mainView, attribute: .Right, multiplier: 1.0, constant: -1)
                
            }else{
                
                let nextButton = buttons[index+1]
                rightConstraint = NSLayoutConstraint(item: button, attribute: .Right, relatedBy: .Equal, toItem: nextButton, attribute: .Left, multiplier: 1.0, constant: -1)
            }
            
            
            var leftConstraint : NSLayoutConstraint!
            
            if index == 0 {
                
                leftConstraint = NSLayoutConstraint(item: button, attribute: .Left, relatedBy: .Equal, toItem: mainView, attribute: .Left, multiplier: 1.0, constant: 1)
                
            }else{
                
                let prevtButton = buttons[index-1]
                leftConstraint = NSLayoutConstraint(item: button, attribute: .Left, relatedBy: .Equal, toItem: prevtButton, attribute: .Right, multiplier: 1.0, constant: 1)
                
                let firstButton = buttons[0]
                var widthConstraint = NSLayoutConstraint(item: firstButton, attribute: .Width, relatedBy: .Equal, toItem: button, attribute: .Width, multiplier: 1.0, constant: 0)
                
                widthConstraint.priority = 800
                mainView.addConstraint(widthConstraint)
            }
            
            mainView.addConstraints([topConstraint, bottomConstraint, rightConstraint, leftConstraint])
        }
    }
    
    
    func ballOut (button: UIButton!) {
        
 
        
        UIView.animateWithDuration(2.0, animations: {
            button.layer.cornerRadius = 2.95 * button.bounds.size.width
            
          
            
            
        })
        
        
    }
    
    
    
    
    func addConstraintsToInputView(inputView: UIView, rowViews: [UIView]){
        
        for (index, rowView) in enumerate(rowViews) {
            var rightSideConstraint = NSLayoutConstraint(item: rowView, attribute: .Right, relatedBy: .Equal, toItem: inputView, attribute: .Right, multiplier: 1.0, constant: -1)
            
            var leftConstraint = NSLayoutConstraint(item: rowView, attribute: .Left, relatedBy: .Equal, toItem: inputView, attribute: .Left, multiplier: 1.0, constant: 1)
            
            inputView.addConstraints([leftConstraint, rightSideConstraint])
            
            var topConstraint: NSLayoutConstraint
            
            if index == 0 {
                topConstraint = NSLayoutConstraint(item: rowView, attribute: .Top, relatedBy: .Equal, toItem: inputView, attribute: .Top, multiplier: 1.0, constant: 0)
                
            }else{
                
                let prevRow = rowViews[index-1]
                topConstraint = NSLayoutConstraint(item: rowView, attribute: .Top, relatedBy: .Equal, toItem: prevRow, attribute: .Bottom, multiplier: 1.0, constant: 0)
                
                let firstRow = rowViews[0]
                var heightConstraint = NSLayoutConstraint(item: firstRow, attribute: .Height, relatedBy: .Equal, toItem: rowView, attribute: .Height, multiplier: 1.0, constant: 0)
                
                heightConstraint.priority = 800
                inputView.addConstraint(heightConstraint)
            }
            inputView.addConstraint(topConstraint)
            
            var bottomConstraint: NSLayoutConstraint
            
            if index == rowViews.count - 1 {
                bottomConstraint = NSLayoutConstraint(item: rowView, attribute: .Bottom, relatedBy: .Equal, toItem: inputView, attribute: .Bottom, multiplier: 1.0, constant: 0)
                
            }else{
                
                let nextRow = rowViews[index+1]
                bottomConstraint = NSLayoutConstraint(item: rowView, attribute: .Bottom, relatedBy: .Equal, toItem: nextRow, attribute: .Top, multiplier: 1.0, constant: 0)
            }
            
            inputView.addConstraint(bottomConstraint)
        }
        
    }
}
