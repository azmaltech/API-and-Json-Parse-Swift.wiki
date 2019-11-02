

import Foundation
import UIKit

class Category: NSObject{
    
    // var id: Int?
    var id: String?
    var image: String?
    var name: String?
}




class CategoryCollectionView: UICollectionViewController, UICollectionViewDelegateFlowLayout {
    
    var homeCollectionViewCon: HomeCollectionViewController?
    
    var categoryCellId = "categorycellid"
    var arrCategory = [Category]()
    
    
    
    
   
    
    
    
    func loadCategoryList(POST_PARAMETERS: Dictionary<String, String>){
        
        ActivityIndicator.customActivityIndicatory(self.view, startAnimate: true)
        
        NetworkRequestAPI.postAndGet(params: POST_PARAMETERS, url: Configuration.URL_PRODUCT_TYPE_LIST) { (response, error) in
            
            //   print("category url \(url)")
            DispatchQueue.main.async(execute: {
                
                // first of all convert json to the data
                
                let json: [String:Any] = response
                
                // print("store response \(response)")
                
                if(!error)  {
                    
                    do {
                        //    let data1 =  try NSJSONSerialization.dataWithJSONObject(json, options: NSJSONWritingOptions.PrettyPrinted) //  // the data will be converted to the string
                        //    print(convertedString)
                        
                        
                        let items = json["categories"] as? [[String: Any]] ?? []
                        
                        for item in items {
                            //print(json)
                            let oCategory = Category()
                            
                            let id = item["id"] as? AnyObject
                            oCategory.id = String(describing: id!)
                            
                            
                            // oCategory.id = item["id"] as AnyObject as? String
                            oCategory.image = item["image_for_app"] as? String
                            oCategory.name = item["name"] as? String
                            
                            self.arrCategory.append(oCategory)
                            
                        }
                    } catch let error as NSError {
                        print(error)
                    }
                    
                    DispatchQueue.main.async(execute: {
                        ActivityIndicator.customActivityIndicatory(self.view, startAnimate: false)
                        self.collectionView?.reloadData()
                    })
                    
                }
                
                
                ActivityIndicator.customActivityIndicatory(self.view, startAnimate: false)
            })
            
        }
    }
    
    
    static var productNavTitle = "PRODUCT"
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        
        
        //TableViewSize.width = self.tableView.frame.width
        navigationController?.isNavigationBarHidden = false
        
        //self.loadCategoryList()
        
        let AR_POST_PARAMETERS = ["language": languageType]
        
        self.loadCategoryList(POST_PARAMETERS: AR_POST_PARAMETERS)
        
        //       navigationItem.title = CategoryCollectionView.productNavTitle
        
        navigationItem.backBarButtonItem = UIBarButtonItem(title: "", style: .plain, target: nil, action: nil)
        
        
        collectionView?.backgroundColor = UIColor(red:0.93, green:0.93, blue:0.93, alpha:1.0)
        
        collectionView?.register(CategoryCell.self, forCellWithReuseIdentifier: categoryCellId)
    }
    
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        //        let user_id = UserDefaults.standard.string(forKey: "user_id")
        //
        //        if user_id != nil {
        //
        //            print(" cart  not nill")
        //
        //            navCartLabel.backgroundColor = .red
        //            navCartLabel.textColor = .white
        //
        //        } else {
        //
        //            print("cart nil ")
        //            navCartLabel.backgroundColor = .clear
        //            navCartLabel.textColor = .clear
        //        }
        
        showTopMenuBar(title: CategoryCollectionView.productNavTitle, isManu: true, isCart: true, isSearch: true)
        
    }
    
    func signInController() {
        let control = SignInViewController()
        navigationController?.pushViewController(control, animated: true)
    }
    
    
    
    
    
    func showCategoryDetailSegue() {
        
        let detailcontroller = UIViewController()
        navigationController?.pushViewController(detailcontroller, animated: true)
    }
    
    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return arrCategory.count
    }
    
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: categoryCellId, for: indexPath) as! CategoryCell
        
        cell.categoryImageLabel.text = arrCategory[indexPath.item].name
        
        if let profileImageUrl = arrCategory[indexPath.item].image {
            
            cell.categoryImage.loadImageUsingUrlString(profileImageUrl)
            
        }
        
        //cell.category = arrCategory[indexPath.item]
        return cell
        
        
    }
    
    
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        return CGSize(width: (view.frame.width / 3) - (view.frame.width / 37.5), height: (view.frame.width / 3) - (view.frame.width / 37.5))
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, insetForSectionAt section: Int) -> UIEdgeInsets {
        return UIEdgeInsetsMake(view.frame.width / 37.5, view.frame.width / 37.5, 0, view.frame.width / 37.5)
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return 6
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat {
        return 0
    }
    
    override func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
        

        
        
       
        // controller1.product_id = arrCategory[indexPath.item].id!
        
        //        guard let idInt = arrCategory[indexPath.item].id else {
        //            return
        //        }
        
        //let idInt: Int = Int(arrCategory[indexPath.item].id!)!
        
        
//        if let id_if = Int(arrCategory[indexPath.item].id!){
//             print("category didSelect id 0 id_if = \(id_if)")
//        }
//
//
//
//
//        print("category didSelect id 2 \((arrCategory[indexPath.item].id! as NSString).integerValue)")
//
//        let a:Int? = Int(arrCategory[indexPath.item].id!)
//        print("category didSelect id 3 a = \(a)")
//
//
//
//        let number = Int(arrCategory[indexPath.item].id!)
//        print("category didSelect id 4 number = \(number)")
//
//
//             print("category didSelect id  \(arrCategory[indexPath.item].id)")
//
//        if let number2 = Int(arrCategory[indexPath.item].id!) {
//            print("category didSelect id 5 number2 = \(number2)")
//        }
//
//        guard let id  =  Int(arrCategory[indexPath.item].id!) else {
//            return
//        }
//
//        print("category didSelect id 6 id = \(id)")
        
    
        if let id = arrCategory[indexPath.item].id{
            
            let controller1 = ListTableView()
            controller1.product_id = id
            print("category didSelect id 0 id = \(id)")
            
            
            
            let titleText = arrCategory[indexPath.item].name!
            controller1.listTableItemTitle = titleText.uppercased()
            navigationController?.pushViewController(controller1, animated: true)
        } else {
            
        }
           print("category didSelect id 6 id = \(arrCategory[indexPath.item].id!)")
        
//        let controller1 = ListTableView()
//        controller1.product_id = arrCategory[indexPath.item].id!
//
//
//        let titleText = arrCategory[indexPath.item].name!
//        controller1.listTableItemTitle = titleText.uppercased()
//        navigationController?.pushViewController(controller1, animated: true)
    }
    
    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransition(to: size, with: coordinator)
        collectionView?.collectionViewLayout.invalidateLayout()
    }
    
    
    
    
}

class CategoryCell: BaseCell {
    
    //    var category: Category? {
    //        didSet {
    //            categoryImageLabel.text = category?.name
    //            if let profileImageUrl = category?.image {
    //                categoryImage.loadImageUsingUrlString(profileImageUrl)
    //            }
    //
    //
    //        }
    //    }
    
    
    let categoryImage: CustomImageView = {
        let image = CustomImageView()
        image.image = UIImage(named: "default")
        image.contentMode = .scaleAspectFit
        //        image.layer.borderWidth = 0.1
        //        image.layer.masksToBounds = true
        image.translatesAutoresizingMaskIntoConstraints = false
        return image
    }()
    
    let categoryImageLabel: UILabel = {
        
        let label = UILabel()
        label.text = "category label name"
        
        //label.font = UIFont.systemFont(ofSize: 10)
        
        label.textAlignment = .center
        label.numberOfLines = 2
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()
    
    override func setupCell() {
        backgroundColor = .white
        
        //        // delete those before post
        //        backgroundColor = .cyan
        //        categoryImage.backgroundColor = .lightGray
        //        categoryImageLabel.backgroundColor = .green
        
        addSubview(categoryImage)
        
        categoryImageLabel.font = UIFont.systemFont(ofSize: CollectionViewSize.width / 40)
        addSubview(categoryImageLabel)
        
        
        
        
        
        categoryImage.widthAnchor.constraint(equalToConstant: CollectionViewSize.width / 4 ).isActive = true
        categoryImage.heightAnchor.constraint(equalToConstant: CollectionViewSize.width / 4).isActive = true
        
        categoryImage.topAnchor.constraint(equalTo: topAnchor).isActive = true
        //      categoryImage.rightAnchor.constraint(equalTo: rightAnchor).isActive = true
        //      categoryImage.leftAnchor.constraint(equalTo: leftAnchor).isActive = true
        categoryImage.centerXAnchor.constraint(equalTo: self.centerXAnchor).isActive = true
        categoryImage.bottomAnchor.constraint(equalTo: categoryImageLabel.topAnchor).isActive = true
        
        categoryImageLabel.widthAnchor.constraint(equalToConstant: frame.width).isActive = true
        //categoryImageLabel.heightAnchor.constraint(equalToConstant: frame.height / 5).isActive = true
        
        categoryImageLabel.topAnchor.constraint(equalTo: categoryImage.bottomAnchor).isActive = true
        categoryImageLabel.rightAnchor.constraint(equalTo: rightAnchor).isActive = true
        categoryImageLabel.leftAnchor.constraint(equalTo: leftAnchor).isActive = true
        categoryImageLabel.bottomAnchor.constraint(equalTo: bottomAnchor).isActive = true
        
        
    }
}


