//
//  ClientHTTPNetworking.swift
//  MovieProject
//
//  Created by Mohammad Azmal on 31/10/19.
//  Copyright © 2019 AznazGame. All rights reserved.
//

import Foundation

typealias CompletionHandler = (_ data:Data?,_ error: String?) -> Void

class ClientHTTPNetworking{
    
    let session: URLSession
    
    init(session: URLSession = URLSession.shared) {
        self.session = session
    }
    
    func postDataInsert(jsonURLString :String, jsonBody : Data?, complition : @escaping CompletionHandler){
        guard let url = URL(string: jsonURLString) else {
            complition(nil,"Error: cannot create URL")
            return
        }
        
        guard  jsonBody != nil else {
            complition(nil,"Error: json body nil")
            return
        }
        
        
        do{
            let json = try JSONSerialization.jsonObject(with: jsonBody!) //as? [String: AnyObject]
            print("=====Json Body======")
            print(json)
            
            
            // SwiftSpinner.hide()
        }catch{
            print(error.localizedDescription)
            print("Error: cannot Decode Bill JSON from user")
            // SwiftSpinner.hide()
        }
        
        var signUpRequest = URLRequest(url: url)
        signUpRequest.httpMethod = "POST"
        signUpRequest.addValue("application/json", forHTTPHeaderField: "Content-Type")
        signUpRequest.httpBody = jsonBody
        comunacatedWithBeckend(signUpRequest, complition)
        
    }
    
    func putDataInsert(jsonURLString :String, jsonBody : Data?, complition : @escaping CompletionHandler){
        guard let url = URL(string: jsonURLString) else {
            complition(nil,"Error: cannot create URL")
            return
        }
        
        guard  jsonBody != nil else {
            complition(nil,"Error: json body nil")
            return
        }
        
        var signUpRequest = URLRequest(url: url)
        signUpRequest.httpMethod = "PUT"
        signUpRequest.addValue("application/json", forHTTPHeaderField: "Content-Type")
        signUpRequest.httpBody = jsonBody
        comunacatedWithBeckend(signUpRequest, complition)
        
    }
    
    
    func deletedDataInsert(jsonURLString :String, complition : @escaping CompletionHandler){
        guard let url = URL(string: jsonURLString) else {
            complition(nil,"Error: cannot create URL")
            return
        }
        
        
        var signUpRequest = URLRequest(url: url)
        signUpRequest.httpMethod = "DELETE"
        signUpRequest.addValue("application/json", forHTTPHeaderField: "Content-Type")
        comunacatedWithBeckend(signUpRequest, complition)
        
    }
    
    
    
    func getData(jsonURLString :String, jsonBody : Data?, complition : @escaping CompletionHandler){
        
        
        
        guard let url = URL(string: jsonURLString) else {
            complition(nil,"Error: cannot create URL")
            return
        }
        
        
        var signUpRequest = URLRequest(url: url)
        signUpRequest.httpMethod = "GET"
        comunacatedWithBeckend(signUpRequest, complition)
        
    }
    
    
    fileprivate func comunacatedWithBeckend(_ signUpRequest: URLRequest, _ complition: @escaping CompletionHandler) {
        
//        if Reachability.isConnectedToNetwork(){
//            SwiftSpinner.show("please wait")
//        }else{
//            SwiftSpinner.hide()
//            print("Internet connection FAILED")
//            var alert = UIAlertView(title: "No Internet Connection", message: "Make sure your device is connected to the internet.", delegate: nil, cancelButtonTitle: "OK")
//            alert.show()
//        }
        
        
        let session = URLSession.shared
        let task = session.dataTask(with: signUpRequest) { (data, response, error) in
            //SwiftSpinner.hide()
            guard let data = data else {
                
                complition(nil,error?.localizedDescription)
                return
                
            }
            print("Data : \(data)")
            do{
//                let json = try JSONSerialization.jsonObject(with: data) //as? [String: AnyObject]
//                print(json)
                
                complition(data,nil)
                // SwiftSpinner.hide()
            }catch{
                print(error.localizedDescription)
                print("Error: cannot Decode Bill JSON from user")
                complition(nil,"Error: cannot Decode Bill JSON from user")
                // SwiftSpinner.hide()
            }
        }
        task.resume()
    }
    
}


struct Item: Decodable {
    // let copyright, date, explanation: String
    // let hdurl: String
    // let mediaType, serviceVersion, title: String
    let url: URL
}

class ClientHTTPNetworkingImage{
  static  func laodImage(url: URL,completionHandler: @escaping (_ imageDate:Data) -> Void){
        //let url = URL(string: "https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY")!
                let imageTask = URLSession.shared.dataTask(with: url) { (imageData, _, imageError) in
                    if let imageError = imageError {
                        print(imageError); return
                    }
                    completionHandler(imageData!)
                }
                imageTask.resume()
            }
}
