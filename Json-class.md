
import Foundation
import UIKit
import Firebase

class NetworkRequestApi {
    // post
    
    static func post(params : Dictionary<String, String>, url : String, completion: @escaping (String,Bool) -> ()){
        
        
        let request = NSMutableURLRequest(url: URL(string: url)!)
        let session = URLSession.shared
        request.httpMethod = "POST"
        
        do {
            request.httpBody = try JSONSerialization.data(withJSONObject: params, options: .prettyPrinted)
        } catch let error {
            print(error.localizedDescription)
        }
        
        request.addValue("application/json", forHTTPHeaderField: "Content-Type")
        request.addValue("application/json", forHTTPHeaderField: "Accept")
        
        let task = session.dataTask(with: request as URLRequest, completionHandler: { data, response, error in
            
            guard error == nil else {
                return
            }
            
            guard let data = data else {
                return
            }
            
            do {
                if let json = try JSONSerialization.jsonObject(with: data, options: []) as? [String: Any] {
                    
                    
                    if let error = json["error"] as? Bool {
                        
                        print("NetworkRequestAPI::post->Error Status",error)
                        
                        if(error)
                        {
                            completion((json["error_msg"] as? String)!, true)
                            return
                        }
                        
                        completion("", false)
                        return
                    }
                    
                }
            }
            catch let error as NSError {
                print("NetworkRequestAPI::4->", error.localizedDescription)
                completion(error.localizedDescription, true)
            }
        })
        task.resume()
    }
    
    
    // Post and Get Api
    static func postAndGet(params : Dictionary<String, String>, url : String, completion: @escaping ([String:Any],Bool) -> ()){
        
        
        let request = NSMutableURLRequest(url: URL(string: url)!)
        //  print("Azmal Url ",request)
        let session = URLSession.shared
        request.httpMethod = "POST"
        var msg:[String:Any] = [:]
        
        do {
            request.httpBody = try JSONSerialization.data(withJSONObject: params, options: .prettyPrinted)
        } catch let error {
            print(error.localizedDescription)
        }
        
        request.addValue("application/json", forHTTPHeaderField: "Content-Type")
        request.addValue("application/json", forHTTPHeaderField: "Accept")
        
        let task = session.dataTask(with: request as URLRequest, completionHandler: { data, response, error in
            
            guard error == nil else {
                return
            }
            
            guard let data = data else {
                return
            }
            
            do {
                if let json = try JSONSerialization.jsonObject(with: data, options: []) as? [String: Any] {
                    
                    if let error = json["error"] as? Bool {
                        if(error)
                        {
                            msg["error_msg"] = json["error_msg"]
                            completion(msg as [String:Any], true)
                            
                            print("postAndGet ::",error)
                            return
                        }
                        completion(json, false)
                        // print("postAndGet ::",json)
                        return
                    }
                }
            }
            catch let error as NSError {
                
                msg["error_msg"] = error.localizedDescription
                completion(msg as [String:Any], false)
                
            }
        })
        task.resume()
    }
    
    
    // durbarta.com/mobile-app/news-by-category/list?selected_news_id=1024&search=ban&language=en&category_id=1&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
    
    //        static func getNewsListDataOld2(language: String, access_token : String, pageNo : Int,  completion: @escaping ([Home]? , Error?) -> ()){   // infinite is ok
    static func getNewsListDataOld2(language: String, access_token : String, page : Int, selected_news_id: Int, search: String, category_id: String, unreadNews: String, topNews: String, bookMarkNews: String,  completion: @escaping ([Home]? , Error?) -> ()){
        
        
    
        
        
       
            
        var urlParameterString = ""
        
        var categoryCheck = ""
        
//        let categoryIds: Int? = Int(category_id)
//        for value in categoryIds {
//            categoryCheck = categoryCheck + value
//
//        }
       print("categoryCheck \(categoryCheck)")
        
        if search != "" && category_id != "" {
            
            
            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&search="+search+"&category_id="+category_id
            
            print("newtWorkApi category search id \(category_id)")
            print("category search new \(urlParameterString)")
            
            print("newtWorkApi search text and category")
            
        }
//        else if search != "" {
//
//            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&search="+search
//            print("newtWorkApi  search text")
//
//        }
        else if category_id != "" {
            
            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&category_id="+category_id
            print("newtWorkApi search category")
            
        } else if unreadNews == "unreadNewsIdValue" {
           //http://durbarta.com/mobile-app/news/user/unread/list?language=en&user_id=31&device_id=8d5010d2138364ae&user_id=31&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
            
             let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
            
            let device_id = "8d5010d2138364ae"
            print("newtWorkApi bookMark gmailUserId \(fireBaseUserId)")
            
            //  let subString = "&device_id="+device_id+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            urlParameterString =  Configuration.URL_UNREAD_NEWS+"?language="+language+"&user_id="+fireBaseUserId!+"&device_id="+device_id+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            print("newtWorkApi  unread News  ")
        } else if topNews == "topNewsIdValue" {
            
           // durbarta.com/mobile-app/news/top/list?language=en&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
            
            
            
            urlParameterString =  Configuration.URL_TOP_NEWS+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)
            print("newtWorkApi  top news  ")
        } else if bookMarkNews == "bookMarkIdValue" {
            
        
            
//            durbarta.com/mobile-app/news/favorite/list?language=en&user_id=31&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
    
            
  let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
       
            print("newtWorkApi bookMark fireBaseUserid \(fireBaseUserId)")
        
        
            urlParameterString =  Configuration.URL_FAVORITE_LIST+"?language="+language+"&user_id="+fireBaseUserId!+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            
            print("newtWorkApi  bookMark news \(bookMarkNews)")
            
        } else if Auth.auth().currentUser != nil {
             let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
            
            urlParameterString =  Configuration.URL_NEWS_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&user_id="+fireBaseUserId!+"&page="+String(page)
        }
        else  {
            
             urlParameterString =  Configuration.URL_NEWS_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)
                print("newtWorkApi search without all \(urlParameterString)")
         
        }
        
        
        let url = URL(string: urlParameterString)
        
        
        //   let url = URL(string: Configuration.URL_NEWS_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(pageNo))
        
        print("newtWorkApi  list url \(url!)")
        
        var urlRequest = URLRequest(url: url!)
        urlRequest.httpMethod = "POST"
        
        var productObject = [Home]()
        
        URLSession.shared.dataTask(with:urlRequest) { (urlContent, response, error) in
            
            print("  home news response \(String(describing: response))")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    print("home news  Json \(json)" )
                    
                    let myProducts = json["news"] as? [String: Any]
                    
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        
                        
                        
                        
                        let oHome = Home()
                        
                        oHome.id = dt["id"] as? String
                        oHome.image = dt["image"] as? String
                        oHome.category_name = dt["category_name"] as? String
                        oHome.title = dt["title"] as? String
                        oHome.details = dt["details"] as? String
                        oHome.provider_name = dt["provider_name"] as? String
                        oHome.created_at = dt["created_at"] as? String
                        oHome.author_name = dt["author_name"] as? String
                        oHome.language = dt["language"] as? String
                        oHome.link = dt["link"] as? String
                        oHome.isFavorite = dt["isFavorite"] as? Int
                        oHome.isLiked = dt["isLiked"] as? Int
                        
                        
                       let imageDt = dt["images"] as? [[String: Any]] ?? []
                        
                       imageDt.forEach { dt in
                            
                            oHome.location = dt["location"] as? String
                        }
                        
                        
                        
                        productObject.append(oHome)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    
    
    
    
    static func getHeadLineNewsListData(language: String, access_token : String, page : Int, selected_news_id: Int, search: String, category_id: String, unreadNews: String, topNews: String, bookMarkNews: String,   completion: @escaping ([Home]? , Error?) -> ()){
        
        var urlParameterString = ""
        
        var categoryCheck = ""
        
        //        let categoryIds: Int? = Int(category_id)
        //        for value in categoryIds {
        //            categoryCheck = categoryCheck + value
        //
        //        }
        print("categoryCheck \(categoryCheck)")
        
        if search != "" && category_id != "" {
            
            
            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&search="+search+"&category_id="+category_id
            
            print("newtWorkApi category search id \(category_id)")
            print("category search new \(urlParameterString)")
            
            print("newtWorkApi search text and category")
            
        } else if search != "" {
            
            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&search="+search
            print("newtWorkApi  search text")
            
        } else if category_id != "" {
            
            urlParameterString =  Configuration.URL_NEWS_BY_CATEGORY_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)+"&selected_news_id="+String(selected_news_id)+"&category_id="+category_id
            print("newtWorkApi search category")
            
        } else if unreadNews == "unreadNewsIdValue" {
            //http://durbarta.com/mobile-app/news/user/unread/list?language=en&user_id=31&device_id=8d5010d2138364ae&user_id=31&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
            
            let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
            
            let device_id = "8d5010d2138364ae"
            print("newtWorkApi bookMark gmailUserId \(fireBaseUserId)")
            
            //  let subString = "&device_id="+device_id+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            urlParameterString =  Configuration.URL_UNREAD_NEWS+"?language="+language+"&user_id="+fireBaseUserId!+"&device_id="+device_id+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            print("newtWorkApi  unread News  ")
        } else if topNews == "topNewsIdValue" {
            
            // durbarta.com/mobile-app/news/top/list?language=en&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
            
            
            
            urlParameterString =  Configuration.URL_TOP_NEWS+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)
            print("newtWorkApi  top news  ")
        } else if bookMarkNews == "bookMarkIdValue" {
            
            
            
            //            durbarta.com/mobile-app/news/favorite/list?language=en&user_id=31&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
            
            
            let fireBaseUserId = UserDefaults.standard.string(forKey: "fireBase_user_id")
            
            print("newtWorkApi bookMark fireBaseUserid \(fireBaseUserId)")
            
            
            urlParameterString =  Configuration.URL_FAVORITE_LIST+"?language="+language+"&user_id="+fireBaseUserId!+"&ACCESS_TOKEN="+access_token+"&page=\(page)"
            
            print("newtWorkApi  bookMark news \(bookMarkNews)")
        } else {
            
            urlParameterString =  Configuration.URL_NEWS_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)
            print("newtWorkApi search without all \(urlParameterString)")
        }
        
        
        let url = URL(string: urlParameterString)
        
        
        //   let url = URL(string: Configuration.URL_NEWS_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(pageNo))
        
        print("newtWorkApi  list url \(url!)")
        
        var urlRequest = URLRequest(url: url!)
        urlRequest.httpMethod = "POST"
        
        var productObject = [Home]()
        
        URLSession.shared.dataTask(with:urlRequest) { (urlContent, response, error) in
            
            print("  home news response \(String(describing: response))")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    print("home news  Json \(json)" )
                    
                    let myProducts = json["news"] as? [String: Any]
                    
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        
                        
                        
                        
                        let oHome = Home()
                        
                        oHome.id = dt["id"] as? String
                        oHome.image = dt["image"] as? String
                        oHome.category_name = dt["category_name"] as? String
                        oHome.title = dt["title"] as? String
                        oHome.details = dt["details"] as? String
                        oHome.provider_name = dt["provider_name"] as? String
                        oHome.created_at = dt["created_at"] as? String
                        oHome.author_name = dt["author_name"] as? String
                        oHome.language = dt["language"] as? String
                        oHome.link = dt["link"] as? String
                        oHome.isFavorite = dt["isFavorite"] as? Int
                        
                        let imageDt = dt["images"] as? [[String: Any]] ?? []
                        
                        imageDt.forEach { dt in
                            
                            oHome.location = dt["location"] as? String
                        }
                        
                        
                        
                        productObject.append(oHome)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    
    
    
    static func getVideoNewsListData(language: String, access_token : String, page : Int,   completion: @escaping ([Home]? , Error?) -> ()){
        
        
        // durbarta.com/mobile-app/news/video/list?language=en&ACCESS_TOKEN=AIzaSyD5OjfQdY_60BhNbJFnXYncVDI1X36suV8PX7nOSR5rNQ2ig8FbdK1TwuSGQk_lnK7YHzp98Ae1wHZl8yTmA
        let urlParameterString = Configuration.URL_VIDEO_LIST+"?language="+language+"&ACCESS_TOKEN="+access_token+"&page="+String(page)
        
        
            print("api newsVideo url \(urlParameterString)")
   
        
        
        let url = URL(string: urlParameterString)
        

        
        print("newtWorkApi  list url \(url!)")
        
        var urlRequest = URLRequest(url: url!)
        urlRequest.httpMethod = "POST"
        
        var productObject = [Home]()
        
        URLSession.shared.dataTask(with:urlRequest) { (urlContent, response, error) in
            
            print("  video news response \(String(describing: response))")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    print("video news  Json \(json)" )
                    
                    let myProducts = json["news"] as? [String: Any]
                    
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        
                        
                        let oHome = Home()
                        
                        oHome.id = dt["id"] as? String
                        oHome.image = dt["image"] as? String
                        oHome.category_name = dt["category_name"] as? String
                        oHome.title = dt["title"] as? String
                        oHome.details = dt["details"] as? String
                        oHome.provider_name = dt["provider_name"] as? String
                        oHome.created_at = dt["created_at"] as? String
                        oHome.author_name = dt["author_name"] as? String
                        oHome.language = dt["language"] as? String
                        oHome.link = dt["link"] as? String
                        oHome.isFavorite = dt["isFavorite"] as? Int
                        
                        let imageDt = dt["images"] as? [[String: Any]] ?? []
                        
                        imageDt.forEach { dt in
                            
                            oHome.location = dt["location"] as? String
                        }
                        
                        
                        
                        productObject.append(oHome)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    
    
}
