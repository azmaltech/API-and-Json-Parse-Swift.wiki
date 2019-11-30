import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        
        let urlString = "http://api.fixer.io/latest"
        
        let url = URL(string: urlString)  //null
        
        
        
        
//        if let _url = url {
//            
//           let request = URLRequest(url: _url)
//        }
        
                guard let _url = url else {
                   print("url not valid .. ")
                   return
                }
        
         let request = URLRequest(url: _url)
        
        let task = URLSession.shared.dataTask(with: request) { (data, response, error) in
            
           
            /* GUARD: Did we get a successful 2XX response? */
//            guard let statusCode = (response as? HTTPURLResponse)?.statusCode, statusCode >= 200 && statusCode <= 299 else {
//                print("Your request returned a status code other than 2xx!")
//                return
//            }
            
            //print("reponse code \((response as? HTTPURLResponse)?.statusCode)")
            
            
           
            
            guard let status = ((response as? HTTPURLResponse)?.statusCode) else {
            
                print("not sucess")
                
            return
                
            }
            
            if status > 199 || status < 300 {
                
                print("success 2xx")
            }else {
               print("not sucess \(status)")
            }
            
            if error == nil {
                
                print("data downlaod successfully ")
                print(data)
            }else {
                  print("data downlaod failed ")
               print(error)
            
            }
            
            guard let _data = data else {
            
                  print("data not found....")
            return
            }
            
            
            
            do {
                //create json object from data
               let  json = try JSONSerialization.jsonObject(with: _data, options: [])
                
                print(json)
                
                
                
            } catch let error {
                print(error.localizedDescription)
            }
            
        }
        
        task.resume()
        
        
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }


}
