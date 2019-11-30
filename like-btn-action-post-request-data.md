 @IBAction func likeBtnClick(_ sender: Any) {
        
   
        
        let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
     let deviceId = UIDevice.current.identifierForVendor!.uuidString
        
        if Auth.auth().currentUser != nil {
            likeBtnLabel.text = "1"
            
            self.likeBtn.setImage(UIImage(named: "like_blue"), for: .normal)
            
            
            print("like btn click is selected")
            
            
            let url = URL(string: Configuration.LIKE+"?news_id="+newsIdValue+"&user_id="+fireBaseUserId!+"&ACCESS_TOKEN="+accessToken)
            
            print("like add  all before \(url)")
            
            let POST_PARAMETERS = ["news_id": newsIdValue,
                                   "user_id": fireBaseUserId,
                                   "ACCESS_TOKEN": accessToken,
                                   "device_id": deviceId
                
            ]
            print("Post_parameter   \(POST_PARAMETERS)")
            
            likeNewsPostData(POST_PARAMETERS: POST_PARAMETERS as! Dictionary<String, String>)
            
            
            
        } else {
            print("you need to sigh in")
            uiViewController?.alertMessageSignInPushEx()
        }
        
    }