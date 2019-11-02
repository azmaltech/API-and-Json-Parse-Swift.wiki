


import Foundation

class NetworkRequestAPI {
    
    
    
    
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
    
    
//    let data1 =  try NSJSONSerialization.dataWithJSONObject(json, options: NSJSONWritingOptions.PrettyPrinted) // first of all convert json to the data
//    let convertedString = String(data: data1, encoding: NSUTF8StringEncoding) // the data will be converted to the string
//    print(convertedString)
    
    
    static func postAndGetString(params : Dictionary<String, String>, url : String, completion: @escaping ([String:Any],Bool) -> ()){


        let request = NSMutableURLRequest(url: URL(string: url)!)
        //  print("Azmal Url ",request)
        let session = URLSession.shared
        request.httpMethod = "POST"
        var msg:[String:Any] = [:]

        do {
            request.httpBody = try JSONSerialization.data(withJSONObject: params, options: .prettyPrinted)
            
          // let convertedRequestString = String(data: request, encoding: String.Encoding.utf8)
            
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
    

    static func getHomeDataByPostRequest(url : String, completion: @escaping ([String:Any],Bool) -> ()){
        
       // print("description url \(url)")
        
        let request = NSMutableURLRequest(url: URL(string: url)!)
        //  print("Azmal Url ",request)
        let session = URLSession.shared
        request.httpMethod = "POST"
        var msg:[String:Any] = [:]
        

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
    
    static func getPaymentData(completion: @escaping (User? , Error?) -> ()){
        
        
        let user_id = UserDefaults.standard.string(forKey: "user_id")
        let url = URL(string: Configuration.FETCH_SHIPPING_AND_TAX_DATA+"?user_id="+user_id!)
        
    //    print("getPaymentData "+(url?.absoluteString)!)
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            if error != nil {
                
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    // let dt = json["user"] as? [String:Any]
                    
                    let oUser = User()
                    
                    let id = json["id"] as? AnyObject
                    oUser.id = String(describing: id!)
                    
                    let totalInvoice = json["total_invoice"] as? AnyObject
                    oUser.total_invoice = String(describing: totalInvoice!)
                    
                    let shippingCharge = json["shipping_charge"] as? AnyObject
                    oUser.shipping_charge = String(describing: shippingCharge!)
                    
                    let vat = json["vat"] as? AnyObject
                    oUser.vat = String(describing: vat!)
                    
                    
                    let totalPayment = json["total_payment"] as? AnyObject
                    oUser.total_payment = String(describing: totalPayment!)
                    
                    
                    completion(oUser, false as? Error)
                    
                } catch let error as NSError {
                    print(error)
                    completion(nil, true as? Error)
                }
            }
            }.resume()
    }
    
    static func getProfileData(completion: @escaping (User? , Error?) -> ()){
        
        
        let user_id = UserDefaults.standard.string(forKey: "user_id")
        let url = URL(string: Configuration.USER_PROFILE+"?user_id="+user_id!)
        
      //  print("getProfileData "+(url?.absoluteString)!)
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            if error != nil {
                
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    let dt = json["user"] as? [String:Any]
                    
                    let oUser = User()
                    
                    let id = dt?["id"] as? AnyObject
                    oUser.id = String(describing: id!)
                    
                    oUser.name = dt?["username"] as? String
                    oUser.image = dt?["photo"] as? String
                    oUser.email = dt?["email"] as? String
                    
                    let countryCode = dt?["country_code"] as? AnyObject
                    oUser.country_code = String(describing: countryCode!)
                    
                    oUser.phone_number = dt?["phone"] as? String
                    
                    oUser.street = dt?["street"] as? String
                    oUser.state = dt?["state"] as? String
                    oUser.zip = dt?["zip"] as? String
                    
                    oUser.city_name =   dt?["city_name"] as? String
                    oUser.country_name = dt?["country_name"] as? String
                    
                    let countryId = dt?["country_id"] as? AnyObject
                    oUser.country_id = String(describing: countryId!)
                    
                    let cityId = dt?["city_id"] as? AnyObject
                    oUser.city_id = String(describing: cityId!)
                    
                    
                    CartCollectinViewCellOne.tickCountryId = oUser.country_id!
                    //let cityId: String = "\(oUser.city_id)"
                    CartCollectinViewCellOne.tickCityId = oUser.city_id!
                    
                    completion(oUser, false as? Error)
                    
                } catch let error as NSError {
                    print(error)
                    completion(nil, true as? Error)
                }
            }
            }.resume()
    }
    
    
    static func getWishListData(completion: @escaping ([WishList]? , Error?) -> ()){
        let user_id = UserDefaults.standard.string(forKey: "user_id")
        let url = URL(string: Configuration.URL_TO_ADD_CART_FOR_MAINACTIVITY+"?user_id="+user_id!)
        
      //  print("cartItemByUser "+(url?.absoluteString)!)
        
        var arrCartItem = [WishList]()
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            if error != nil {
                
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    let myData = json["cart_items"] as? [[String:Any]]
                    
                    
                    myData?.forEach { dt in
                        
                        let oCartItem = WishList()
                        
                        
                        
                        let id = dt["id"] as? AnyObject
                        oCartItem.id = String(describing: id!)
                        
                        let buyerId=dt["buyer_id"] as? AnyObject
                        oCartItem.buyer_id = String(describing: buyerId!)
                        
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oCartItem.product_id = String(describing: product_id!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oCartItem.quantity = String(describing: quantity!)
                        
                        oCartItem.created_at=dt["created_at"] as? String
                        oCartItem.name = dt["name"] as? String
                     
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oCartItem.newPrice = String(describing: newPrice!)
                        
                        let totalPricePerItem=dt["total_price_per_item"] as? AnyObject
                        oCartItem.total_price_per_item = String(describing: totalPricePerItem!)
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
              
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oCartItem.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oCartItem.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oCartItem.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oCartItem.sell_count = String(describing: sell_count!)
                        
                        arrCartItem.append(oCartItem)
                        
                     //   print("arrCartItem"+String(describing: oCartItem.average_rating))
                    }
                    
                    completion(arrCartItem, false as? Error)
                    
                } catch let error as NSError {
                    print(error)
                    completion(nil, true as? Error)
                }
            }
            }.resume()
    }
    
    
    
    static func cartItemByUser(completion: @escaping ([CartItem]? , Error?) -> ()){
        let user_id = UserDefaults.standard.string(forKey: "user_id")
        let url = URL(string: Configuration.URL_TO_ADD_CART_FOR_MAINACTIVITY+"?user_id="+user_id!)
        
        //  print("cartItemByUser "+(url?.absoluteString)!)
        
        var arrCartItem = [CartItem]()

        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            if error != nil {
                
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    let myData = json["cart_items"] as? [[String:Any]]
                    
//                    print("cart json \(json)")
//                     print("cart myData \(myData)")
                   // print("cart response sojib \(response)")

                    CartCollectinViewCellZero.isShipmentAvailable = 0
                    
                    myData?.forEach { dt in
                        
                        let oCartItem = CartItem()
                        
                        
                        
                        let id = dt["id"] as? AnyObject
                        oCartItem.id = String(describing: id!)
                        
                        let buyerId = dt["buyer_id"] as? AnyObject
                        oCartItem.id = String(describing: buyerId!)
                        
                        let productId=dt["product_id"] as? AnyObject
                        oCartItem.product_id = String(describing: productId!)
                        
                     
                        
                         oCartItem.is_shipment=dt["is_shipment"] as? Bool
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oCartItem.quantity = String(describing: quantity!)

                        
                     
                        
                        let totalQuantity = dt["total_quantity"] as? AnyObject
                        oCartItem.total_quantity = String(describing: totalQuantity!)
                        
                        oCartItem.created_at=dt["created_at"] as? String
                        oCartItem.name = dt["name"] as? String
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oCartItem.discount_type = String(describing: discount_type!)
                        
                        let price = dt["price"] as? AnyObject
                        oCartItem.price = String(describing: price!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oCartItem.new_price = String(describing: newPrice!)
                        
                        let totalPricePerItem=dt["total_price_per_item"] as? AnyObject
                        oCartItem.total_price_per_item = String(describing: totalPricePerItem!)
                        
                        oCartItem.store_name = dt["store_name"] as? String
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                        
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oCartItem.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oCartItem.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oCartItem.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oCartItem.sell_count = String(describing: sell_count!)

                        
                        arrCartItem.append(oCartItem)
                        
                        // print("arrCartItem"+String(describing: oCartItem.average_rating))
                    }
                    
                    completion(arrCartItem, false as? Error)
                    
                } catch let error as NSError {
                    print(error)
                    completion(nil, true as? Error)
                }
            }
            }.resume()
    }
    

    
    
    static func moreItemsApi(seller_id : Int, pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        var queryString:String
        
        //  queryString = "?store_id="+String(seller_id)
        queryString = "?seller_id="+String(seller_id)
        let url = URL(string: Configuration.MORE_ITEM_SELLER_URL+queryString+"&page="+String(pageNo)+"&language="+language)
        
      //  print("moreItemsApi url ", (url!))
        
        var productObject = [Product]()
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                   
                //  print("more item \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                      
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        let totalPurchase = dt["total_purchase"] as? AnyObject
                        oProduct.total_purchase = String(describing: totalPurchase!)
                       
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        oProduct.is_featured = dt["is_featured"] as? String
                       
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
            
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                   
                    print(error)
                    completion(nil, error)
                }
            }
            }.resume()
    }
    
    static func moreItemsApiWithUserId(seller_id : Int, userId: Int, pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        var queryString:String
        
        //  queryString = "?store_id="+String(seller_id)
        queryString = "?seller_id="+String(seller_id)
        let url = URL(string: Configuration.MORE_ITEM_SELLER_URL+queryString+"&user_id="+String(userId)+"&page="+String(pageNo)+"&language="+language)
        
       // print("moreItemsApi url ", (url!))
        
        var productObject = [Product]()
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                   // print("more item \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        oProduct.is_featured = dt["is_featured"] as? String
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                      
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                     
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    print(error)
                    completion(nil, error)
                }
            }
            }.resume()
    }
    

  
        
    static func getPropductListByCategory(productId : String, pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
   
        let url = URL(string: Configuration.URL_GET_PRODUCT+"?product_type_id=\(productId)&page="+String(pageNo)+"&language="+language)
       
        print("product list url \(url)")
        
        var productObject = [Product]()
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
           print("sojib\(response)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                   
                   print("MY Json \(json)" )
                    
                     let myProducts = json["products"] as? [String: Any]
                    

                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        
//                        let id = item["id"] as? AnyObject
//                        oCategory.id = String(describing: id)
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                         oProduct.discount_type = String(describing: discount_type!)
                        
                        let business_type = dt["business_type"] as? AnyObject
                         oProduct.business_type = String(describing: business_type!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                         oProduct.quantity = String(describing: quantity!)
                        
                         let oldPrice = dt["oldPrice"] as? AnyObject
                         oProduct.oldPrice = String(describing: oldPrice!)
                        
                      let newPrice = dt["newPrice"] as? AnyObject
                         oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                   let is_favorite = dt["is_favorite"] as? AnyObject
                         oProduct.is_favorite = String(describing: is_favorite!)
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                         oProduct.seller_id = String(describing: seller_id!)
                      
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                       
                       let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                         oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                         oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)

                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                  // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    
   
    
    static func getWishListDataForMenu(userId: String, isFavorite: String, pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        let url = URL(string: Configuration.URL_GET_PRODUCT+"?page="+String(pageNo)+"&user_id="+userId+"&is_favorite="+isFavorite+"&language="+language)
        
   //print("Wish list url \(url)")
        
        var productObject = [Product]()
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            //            print("sojib\(response)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    // print("MY Json \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    
                    
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        
                        //                        let id = item["id"] as? AnyObject
                        //                        oCategory.id = String(describing: id)
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oProduct.discount_type = String(describing: discount_type!)
                        
                        let business_type = dt["business_type"] as? AnyObject
                        oProduct.business_type = String(describing: business_type!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oProduct.quantity = String(describing: quantity!)
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                        
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    
    
    static func getHomeNewProductData(pageNo : Int, language: String, completion: @escaping ([Home]? , Error?) -> ()){
        
        
        let url = URL(string: Configuration.HOME_URL+"?page="+String(pageNo)+"&language="+language)
        
        //   print(Configuration.URL_GET_PRODUCT+"?product_type_id="+String(productId)+"&page="+String(pageNo))
        
        //print(" hone new product \(url)")
        
        var productObject = [Home]()
        
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            //print("hone new product \(response!)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    // print("MY Json \(json)" )
                    
                    let myProducts = json["new_products"] as? [String: Any]
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Home()
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        //oProduct.product_id = dt["product_id"] as? Int
                        oProduct.product_name = dt["product_name"] as? String
                       oProduct.product_image = dt["product_image"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oProduct.discount_type = String(describing: discount_type!)
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                      
                      
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }

    
    static func getSearchList(pageNo : Int , completion: @escaping ([Product]? , Error?) -> ()){
        
        
        let url = URL(string: Configuration.SEARCH_URL+"?page="+String(pageNo))
        //   print(Configuration.URL_GET_PRODUCT+"?product_type_id="+String(productId)+"&page="+String(pageNo))
        
        var productObject = [Product]()
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
            //            print("sojib\(response)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                    // print("MY Json \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        
                        //                        let id = item["id"] as? AnyObject
                        //                        oCategory.id = String(describing: id)
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oProduct.discount_type = String(describing: discount_type!)
                        
                        let business_type = dt["business_type"] as? AnyObject
                        oProduct.business_type = String(describing: business_type!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oProduct.quantity = String(describing: quantity!)
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                        
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }
    

  
        
        
    static func getPopupSearchList(sendText : String, pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        
        guard let url = URL(string: Configuration.URL_GET_PRODUCT+"?deal_search="+String(sendText)+"&page="+String(pageNo)+"&language="+language) else {
            return
        }
        //   print(Configuration.URL_GET_PRODUCT+"?product_type_id="+String(productId)+"&page="+String(pageNo))
     print("search url \(url)")
//        guard let name = nameField.text else {
//            show("No name to submit")
//            return
//        }
        
        var productObject = [Product]()
        
        URLSession.shared.dataTask(with:(url)) { (urlContent, response, error) in
            
                   //  print("sojib\(response)")
            
            if error != nil {
                
                print("sear api error \(error)")
            }
            else {
                
                
                
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
              
                  //  print("search Json \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    
                    if let myData = myProducts?["data"] as? [[String:Any]] {
                        
                        myData.forEach { dt in
                            
                            let oProduct = Product()
                            
                            //                        let id = item["id"] as? AnyObject
                            //                        oCategory.id = String(describing: id)
                            
                            let id = dt["id"] as? AnyObject
                            oProduct.id = String(describing: id!)
                            
                            let product_id = dt["product_id"] as? AnyObject
                            oProduct.product_id = String(describing: product_id!)
                            
                            oProduct.product_name = dt["product_name"] as? String
                            
                            oProduct.product_image = dt["product_image"] as? String
                            oProduct.store_name = dt["store_name"] as? String
                            oProduct.store_address = dt["store_address"] as? String
                            oProduct.descriptionMy = dt["product_description"] as? String
                            
                            let discout = dt["discount"] as? AnyObject
                            oProduct.discount = String(describing: discout!)
                            
                            let discount_type = dt["discount_type"] as? AnyObject
                            oProduct.discount_type = String(describing: discount_type!)
                            
                            let business_type = dt["business_type"] as? AnyObject
                            oProduct.business_type = String(describing: business_type!)
                            
                            let quantity = dt["quantity"] as? AnyObject
                            oProduct.quantity = String(describing: quantity!)
                            
                            let oldPrice = dt["oldPrice"] as? AnyObject
                            oProduct.oldPrice = String(describing: oldPrice!)
                            
                            let newPrice = dt["newPrice"] as? AnyObject
                            oProduct.newPrice = String(describing: newPrice!)
                            
                            oProduct.total_purchase = dt["total_purchase"] as? String
                            
                            let is_favorite = dt["is_favorite"] as? AnyObject
                            oProduct.is_favorite = String(describing: is_favorite!)
                            
                            let seller_id = dt["seller_id"] as? AnyObject
                            oProduct.seller_id = String(describing: seller_id!)
                            
                            
                            oProduct.product_description = dt["product_description"] as? String
                            
                            
                            
                            let ratingDt = dt["rating_info"] as? [String: AnyObject]
                            
                            let final_rating = ratingDt?["final_rating"] as? AnyObject
                            oProduct.final_rating = String(describing: final_rating!)
                            
                            let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                            oProduct.total_user_count = String(describing: total_user_count!)
                            
                            let average_rating = ratingDt?["average_rating"] as? AnyObject
                            oProduct.average_rating = String(describing: average_rating!)
                            
                            let sell_count=dt["sell_count"] as? AnyObject
                            oProduct.sell_count = String(describing: sell_count!)
                            
                            
                            productObject.append(oProduct)
                            
                            
                        }
                        
                       // SearchCollectionViewCon.noProductExist = "  "
                        
                    } else {
                        
                         // SearchCollectionViewCon.noProductExist = String(describing: json["products"]!)
                    }
                    
              
                        
               
                    
                
                  
                    //   CartCollectinViewCellThree.totalInvoice.text = CartCollectionViewController.totalInvoiceTrans+" : \(json["total_invoice"]!)"
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }


  
        
    static func getStoreListByProductStore(sellerId : Int, pageNo : Int , language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        
        let url = URL(string: Configuration.URL_GET_PRODUCT+"?seller_id="+String(sellerId)+"&page="+String(pageNo)+"&language="+language)
  
   // print("getStoreList\(url)")
    var productObject = [Product]()
    URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
        
        //            print("sojib\(response)")
        
        if error != nil {
            print(error ?? "")
        }
        else {
            do {
                let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                
                
                // print("MY Json \(json)" )
                
                let myProducts = json["products"] as? [String: Any]
                let myData = myProducts?["data"] as? [[String:Any]]
                
                myData?.forEach { dt in
                    
                    let oProduct = Product()
                    
                    //                        let id = item["id"] as? AnyObject
                    //                        oCategory.id = String(describing: id)
                    
                    let id = dt["id"] as? AnyObject
                    oProduct.id = String(describing: id!)
                    
                    let product_id = dt["product_id"] as? AnyObject
                    oProduct.product_id = String(describing: product_id!)
                    
                    oProduct.product_name = dt["product_name"] as? String
                    
                    oProduct.product_image = dt["product_image"] as? String
                    oProduct.store_name = dt["store_name"] as? String
                    oProduct.store_address = dt["store_address"] as? String
                    oProduct.descriptionMy = dt["product_description"] as? String
                    
                    let discout = dt["discount"] as? AnyObject
                    oProduct.discount = String(describing: discout!)
                    
                    let discount_type = dt["discount_type"] as? AnyObject
                    oProduct.discount_type = String(describing: discount_type!)
                    
                    let business_type = dt["business_type"] as? AnyObject
                    oProduct.business_type = String(describing: business_type!)
                    
                    let quantity = dt["quantity"] as? AnyObject
                    oProduct.quantity = String(describing: quantity!)
                    
                    let oldPrice = dt["oldPrice"] as? AnyObject
                    oProduct.oldPrice = String(describing: oldPrice!)
                    
                    let newPrice = dt["newPrice"] as? AnyObject
                    oProduct.newPrice = String(describing: newPrice!)
                    
                    oProduct.total_purchase = dt["total_purchase"] as? String
                    
                    let is_favorite = dt["is_favorite"] as? AnyObject
                    oProduct.is_favorite = String(describing: is_favorite!)
                    
                    let seller_id = dt["seller_id"] as? AnyObject
                    oProduct.seller_id = String(describing: seller_id!)
                    
                    
                    oProduct.product_description = dt["product_description"] as? String
                    
                    
                    
                    let ratingDt = dt["rating_info"] as? [String: AnyObject]
                    
                    let final_rating = ratingDt?["final_rating"] as? AnyObject
                    oProduct.final_rating = String(describing: final_rating!)
                    
                    let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                    oProduct.total_user_count = String(describing: total_user_count!)
                    
                    let average_rating = ratingDt?["average_rating"] as? AnyObject
                    oProduct.average_rating = String(describing: average_rating!)
                    
                    let sell_count=dt["sell_count"] as? AnyObject
                    oProduct.sell_count = String(describing: sell_count!)
                    
                    
                    productObject.append(oProduct)
                }
                completion(productObject, nil)
                
            } catch let error as NSError {
                
                print(error)
                completion(nil, error)
            }
        }
        
        }.resume()
}


    static func getDealOfTheDay( pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        
        // let url = URL(string: Configuration.DEAL_LIST_URL+"deal_type?deal_type=1&page="+String(pageNo))
        // http://70doors.com/mobile-app/deal_type?deal_type?deal_type=1&page=1
        let url = URL(string: "http://70doors.com/mobile-app/deal_type?deal_type=1&page=\(pageNo)"+"&language="+language)
       
        
        var productObject = [Product]()
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
                //  print("DEAL LIST RESPONSE \(response)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
              // print("DEAL LIST Json \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        
                        //                        let id = item["id"] as? AnyObject
                        //                        oCategory.id = String(describing: id)
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oProduct.discount_type = String(describing: discount_type!)
                        
                        let business_type = dt["business_type"] as? AnyObject
                        oProduct.business_type = String(describing: business_type!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oProduct.quantity = String(describing: quantity!)
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                        
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
                    }
                    completion(productObject, nil)
                    
                } catch let error as NSError {
                    
                    // print(error)
                    completion(nil, error)
                }
            }
            
            }.resume()
    }

    static func getTrendingOfferList( pageNo : Int, language: String, completion: @escaping ([Product]? , Error?) -> ()){
        
        
        // let url = URL(string: Configuration.DEAL_LIST_URL+"deal_type?deal_type=1&page="+String(pageNo))
        // http://70doors.com/mobile-app/deal_type?deal_type?deal_type=1&page=1
        let url = URL(string: "https://70doors.com/mobile-app/deal_type?deal_type?deal_type=2&page=\(pageNo)"+"&language="+language)

        
        var productObject = [Product]()
        URLSession.shared.dataTask(with:url!) { (urlContent, response, error) in
            
           // print("DEAL LIST RESPONSE \(response)")
            
            if error != nil {
                print(error ?? "")
            }
            else {
                do {
                    let json = try JSONSerialization.jsonObject(with: urlContent!) as! [String:Any]
                    
                    
                   // print("DEAL LIST Json \(json)" )
                    
                    let myProducts = json["products"] as? [String: Any]
                    let myData = myProducts?["data"] as? [[String:Any]]
                    
                    myData?.forEach { dt in
                        
                        let oProduct = Product()
                        
                        //                        let id = item["id"] as? AnyObject
                        //                        oCategory.id = String(describing: id)
                        
                        let id = dt["id"] as? AnyObject
                        oProduct.id = String(describing: id!)
                        
                        let product_id = dt["product_id"] as? AnyObject
                        oProduct.product_id = String(describing: product_id!)
                        
                        oProduct.product_name = dt["product_name"] as? String
                        
                        oProduct.product_image = dt["product_image"] as? String
                        oProduct.store_name = dt["store_name"] as? String
                        oProduct.store_address = dt["store_address"] as? String
                        oProduct.descriptionMy = dt["product_description"] as? String
                        
                        let discout = dt["discount"] as? AnyObject
                        oProduct.discount = String(describing: discout!)
                        
                        let discount_type = dt["discount_type"] as? AnyObject
                        oProduct.discount_type = String(describing: discount_type!)
                        
                        let business_type = dt["business_type"] as? AnyObject
                        oProduct.business_type = String(describing: business_type!)
                        
                        let quantity = dt["quantity"] as? AnyObject
                        oProduct.quantity = String(describing: quantity!)
                        
                        let oldPrice = dt["oldPrice"] as? AnyObject
                        oProduct.oldPrice = String(describing: oldPrice!)
                        
                        let newPrice = dt["newPrice"] as? AnyObject
                        oProduct.newPrice = String(describing: newPrice!)
                        
                        oProduct.total_purchase = dt["total_purchase"] as? String
                        
                        let is_favorite = dt["is_favorite"] as? AnyObject
                        oProduct.is_favorite = String(describing: is_favorite!)
                        
                        let seller_id = dt["seller_id"] as? AnyObject
                        oProduct.seller_id = String(describing: seller_id!)
                        
                        
                        oProduct.product_description = dt["product_description"] as? String
                        
                        
                        
                        let ratingDt = dt["rating_info"] as? [String: AnyObject]
                        
                        let final_rating = ratingDt?["final_rating"] as? AnyObject
                        oProduct.final_rating = String(describing: final_rating!)
                        
                        let total_user_count = ratingDt?["total_user_count"] as? AnyObject
                        oProduct.total_user_count = String(describing: total_user_count!)
                        
                        let average_rating = ratingDt?["average_rating"] as? AnyObject
                        oProduct.average_rating = String(describing: average_rating!)
                        
                        let sell_count=dt["sell_count"] as? AnyObject
                        oProduct.sell_count = String(describing: sell_count!)
                        
                        
                        productObject.append(oProduct)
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




