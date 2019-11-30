         func headlineDataLoad(){

        ActivityIndicator.customActivityIndicatory(self.view, startAnimate: true)
        let url = URL(string: "https://newsapi.org/v2/top-headlines?sources=google-news&apiKey=6f3ba2aaeb5c4b808193b9f98624a122")
        URLSession.shared.dataTask(with: url!){(urlContent, response, error) in
            if error != nil {
                print(error ?? 0)
            } else {
                do{
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    let items = json["articles"] as? [[String: Any]] ?? []
                    
                    for item in items {
                        let oNews = News()
                        oNews.author = item["author"] as? String
                        oNews.title = item["title"] as? String
                        oNews.descriptionNews = item["description"] as? String
                        oNews.url = item["url"] as? String
                        oNews.urlToImage = item["urlToImage"] as? String
                        oNews.publishedAt = item["publishedAt"] as? String
                        self.headLineListArr.append(oNews)
                    }
                } catch let error as NSError {
                    print(error)
                }
            }
            DispatchQueue.main.async(execute: {
                ActivityIndicator.customActivityIndicatory(self.view, startAnimate: false)
                self.headLineTableView.reloadData()
            })
            }.resume()
    }


      class ActivityIndicator {
    
    @discardableResult
    static func customActivityIndicatory(_ viewContainer: UIView, startAnimate:Bool? = true) -> UIActivityIndicatorView {
        let mainContainer: UIView = UIView(frame: viewContainer.frame)
        mainContainer.center = viewContainer.center
        mainContainer.backgroundColor = UIColor(red:1.00, green:1.00, blue:1.00, alpha:1.0)
        mainContainer.alpha = 0.5
        mainContainer.tag = 789456123
        mainContainer.isUserInteractionEnabled = false
        
        let viewBackgroundLoading: UIView = UIView(frame: CGRect(x:0,y: 0,width: 80,height: 80))
        viewBackgroundLoading.center = viewContainer.center
        viewBackgroundLoading.backgroundColor = UIColor(red:0.27, green:0.27, blue:0.27, alpha:1.0)
        viewBackgroundLoading.alpha = 0.5
        viewBackgroundLoading.clipsToBounds = true
        viewBackgroundLoading.layer.cornerRadius = 15
        
        let activityIndicatorView: UIActivityIndicatorView = UIActivityIndicatorView()
        activityIndicatorView.frame = CGRect(x:0.0,y: 0.0,width: 40.0, height: 40.0)
        activityIndicatorView.activityIndicatorViewStyle =
            UIActivityIndicatorViewStyle.whiteLarge
        activityIndicatorView.center = CGPoint(x: viewBackgroundLoading.frame.size.width / 2, y: viewBackgroundLoading.frame.size.height / 2)
        if startAnimate!{
            viewBackgroundLoading.addSubview(activityIndicatorView)
            mainContainer.addSubview(viewBackgroundLoading)
            viewContainer.addSubview(mainContainer)
            activityIndicatorView.startAnimating()
        }else{
            for subview in viewContainer.subviews{
                if subview.tag == 789456123{
                    subview.removeFromSuperview()
                }
            }
        }
        return activityIndicatorView
    }
    
    
    }
