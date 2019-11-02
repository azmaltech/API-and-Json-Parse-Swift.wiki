

import Foundation
import UIKit


class Product: NSObject {
    
    var id: String?
    var product_id : String?
    var product_name: String?
    var descriptionMy: String?
    
    var is_featured: String?
    var seller_id: String?
    var product_image: String?
    var store_name: String?
    var store_address: String?
    var total_purchase: String?
    var is_favorite: String?
    var product_description: String?
    
    var discount: String?
    var discount_type: String?
    var oldPrice: String?
    var newPrice: String?
    
    var final_rating: String?
    var total_user_count: String?
    var average_rating: String?
    
    var sell_count: String?
    
    var business_type: String?
    
    var price: String?
    
    var quantity: String?
}



class ListTableView: UITableViewController{
    
    let listCellid = "listCellidNew"
    var footerCellid = "footerCellid"
    var headerId = "headerid"
    var isInitUILoad = true
    var arrProduct = [[Product]]()
    var product_id:String?
    
    var pageNo = 1
    
    let customView = UIView()
    let button = UIButton()
    
    
 
   // var navItemTitle = ""
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
       
         
        
      
        navigationItem.backBarButtonItem = UIBarButtonItem(title: "", style: .plain, target: nil, action: nil)
        self.initUILoad()
        
      
        
     let refreshControl = UIRefreshControl()
        
        if #available(iOS 10.0, *) {
            tableView.refreshControl = refreshControl
        } else {
            tableView.addSubview(refreshControl)
        }
        
        refreshControl.addTarget(self, action: #selector(refreshDataTop(_:)), for: .valueChanged)
        
        tableView?.backgroundColor = UIColor(red: 247/255, green: 247/255, blue: 247/255, alpha: 9.0)
        
        tableView?.separatorStyle = .none
        tableView?.alwaysBounceVertical = true
        
        tableView.register(ListTableCell.self, forCellReuseIdentifier: listCellid)
        
        
    }
    
    var listTableItemTitle = ""
    
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        
        
     showTopMenuBar(title: listTableItemTitle, isManu: false, isCart: true, isSearch: true)
        
    }
    
   
    

    
    
    //var listLanguage = ""
    
    @objc private func refreshDataTop(_ sender: Any) {
        
   
        
        NetworkRequestAPI.getPropductListByCategory(productId: self.product_id!, pageNo: 1, language: languageType) { (products, error) in
    
            
            DispatchQueue.main.async(execute: {
                if products != nil {
                    self.arrProduct = [products!]
                    print(self.arrProduct.count)
                    
                }else{
                    
                
                    print(error.debugDescription)
                }
                self.refreshControl?.endRefreshing()
                self.isInitUILoad = false
                self.tableView?.reloadData()
                
            })
        }
    }
    
    func initUILoad(){
        
        ActivityIndicator.customActivityIndicatory(self.view, startAnimate: true)
        
        NetworkRequestAPI.getPropductListByCategory(productId: self.product_id!, pageNo: pageNo, language: languageType) { (products, error) in
        
    
            DispatchQueue.main.async(execute: {
                if products != nil {
                    self.pageNo = 1
                    self.arrProduct.append(products!)
                    
                    
               }else{
                    
              print(error.debugDescription)
                }
                
                ActivityIndicator.customActivityIndicatory(self.view, startAnimate: false)
                self.isInitUILoad = false
                self.tableView?.reloadData()
                
            })
        }
    }
    
    func loadMore(complition:@escaping (Bool) -> ()) {
        

        self.pageNo += 1
        
        NetworkRequestAPI.getPropductListByCategory(productId: self.product_id!, pageNo: pageNo, language: languageType) { (products, error) in
       
            
           DispatchQueue.main.async(execute: {
                if error != nil{
                    print(error.debugDescription)
                }
                if products != nil && products?.count ?? 0 > 0{
                    
                    self.arrProduct.append(products!)
                    self.tableView?.insertSections([self.arrProduct.count - 1], with: .fade)
                }else{
                    print("no product left")
                    
                }
                complition(true)
                
            })
        }
    }
    
    
    

    
    func showCategoryDetailSegue() {
        let detailcontroller = UIViewController()
        navigationController?.pushViewController(detailcontroller, animated: true)
    }
 
    let stackViewHeaderBtn: UIStackView = {
        let stackView   = UIStackView()
        stackView.axis  = UILayoutConstraintAxis.horizontal
        stackView.distribution  = UIStackViewDistribution.fillEqually
        stackView.alignment = UIStackViewAlignment.center
        stackView.spacing = 4.0
        return stackView
    }()
    
    
    override func numberOfSections(in tableView: UITableView) -> Int {
        print(arrProduct.count)
        return arrProduct.count
    }
    
    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
       
        if  arrProduct[section].count == 0{
            
           
            
            noDataLabelEx(labelText: HomeCollectionViewController.noProductAvailableTrans)
            
        }
        
         return arrProduct[section].count
       
    }
    
    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {

       // return tableView.dequeueReusableCell(withIdentifier: listCellid, for: indexPath)

        let cell = tableView.dequeueReusableCell(withIdentifier: listCellid, for: indexPath) as! ListTableCell




        var categoryObject = arrProduct[indexPath.section]

        cell.quantityLimitMy = (categoryObject[indexPath.item].quantity! as NSString).integerValue


        cell.uiViewController = self

     cell.listProductId = (categoryObject[indexPath.item].product_id!  as NSString).integerValue


        let text = categoryObject[indexPath.item].product_name
        cell.productLabel.text = text?.uppercased()


      //  cell.storeLabel.text = categoryObject[indexPath.item].store_name

        if let storeText = categoryObject[indexPath.item].store_name {
            cell.storeLabel.text = "at " + storeText
        }

        cell.descriptionLabel.text = categoryObject[indexPath.item].product_description

//        if let address = categoryObject[indexPath.item].store_address{
//            cell.addressLabel.text = address
//            cell.addressLabel.addImageWith(name: "locationOrange", behindText: false)
//        }else {
//            cell.addressLabel.text = ""
//        }



        if let price = categoryObject[indexPath.item].newPrice {
            cell.priceLabel.text = "SAR \(price)"
            cell.priceLabel.textColor = .orange

        } else {
            cell.priceLabel.text = ""
        }

//        if let profileImageUrl = categoryObject[indexPath.item].product_image {
//            cell.productImage.loadImageUsingUrlString(profileImageUrl)
//        }
        if  let imageH = categoryObject[indexPath.item].product_image {

            if imageH != "" {
                cell.productImage.loadImageUsingUrlString(imageH)
            }
            else {

                cell.productImage.image = UIImage(named: "default")
            }
        }

        cell.starAmountLabel.text = " (\(categoryObject[indexPath.item].total_user_count ?? "0"))"

//        if((categoryObject[indexPath.item].sell_count) == 0)
//        {
//            cell.boughtLabel.text = ""
//        }
//        else
//        {
//            cell.boughtLabel.text = "\(categoryObject[indexPath.item].sell_count ?? 1) + Bought"
//        }



        let average_rating = categoryObject[indexPath.item].average_rating


        if(average_rating == "1")
        {
            cell.ratingBtn0.setImage(UIImage(named: "star_red"), for: .normal)
        }
        else if(average_rating == "2")
        {
            cell.ratingBtn0.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn1.setImage(UIImage(named: "star_red"), for: .normal)
        }
        else if(average_rating == "3")
        {
            cell.ratingBtn0.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn1.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn2.setImage(UIImage(named: "star_red"), for: .normal)
        }
        else if(average_rating == "4")
        {
            cell.ratingBtn0.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn1.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn2.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn3.setImage(UIImage(named: "star_red"), for: .normal)
        }
        else if(average_rating == "5")
        {
            cell.ratingBtn0.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn1.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn2.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn3.setImage(UIImage(named: "star_red"), for: .normal)
            cell.ratingBtn4.setImage(UIImage(named: "star_red"), for: .normal)
        }

       // cell.buyOnlineBtn.backgroundColor = .green


//        if let businessText = categoryObject[indexPath.item].business_type {
//
//             print("businessText2\(businessText)")
//        }


        if let businessText = categoryObject[indexPath.item].business_type{
            // print("enquiryValue ++ \(businessText)")
            let businessText2 = "\(businessText)"

            print("businessText\(businessText2)")

            if businessText2 == "2"{
                //  print("enquiry logic +++ \(businessText2)")
                cell.buyOnlineBtn.isHidden = true
                //sendEnquiryBtn.isHidden = false
            } else {
                cell.buyOnlineBtn.isHidden = false


            }
        } else {
        }

        if let disCountType = categoryObject[indexPath.item].discount_type {

            if disCountType == "1" || disCountType == "2" {

                if let oldPrice = categoryObject[indexPath.item].oldPrice {


                      let attributeString: NSMutableAttributedString =  NSMutableAttributedString(string: "SAR \(oldPrice)")
                        attributeString.addAttribute(NSAttributedStringKey.strikethroughStyle, value: 2, range: NSMakeRange(0, attributeString.length))


                        cell.oldPriceLabel.text = "\(oldPrice)"
                        cell.oldPriceLabel.attributedText = attributeString
                        cell.oldPriceLabel.textColor = .lightGray



                } else {
                    cell.oldPriceLabel.text = ""

                }
            } else {
                cell.oldPriceLabel.textColor = .clear
            }


            if disCountType == "1" {

                if let percent = categoryObject[indexPath.item].discount {
                    cell.percentOffLabel.text = "SAR\(percent)"
                    cell.percentOffLabel.backgroundColor = UIColor(red: 255/255, green: 95/255, blue: 103/255, alpha: 1.0)
                    cell.percentOffLabel.textColor = .white
                    cell.percentOffLabel.layer.borderColor = UIColor(red: 255/255, green: 95/255, blue: 103/255, alpha: 1.0).cgColor
                } else {
                    cell.percentOffLabel.text = " "
                }


            } else if disCountType == "2" {
                if let percent = categoryObject[indexPath.item].discount {

                    cell.percentOffLabel.text = "\(percent)% OFF"
                    cell.percentOffLabel.backgroundColor = UIColor(red: 255/255, green: 95/255, blue: 103/255, alpha: 1.0)
                    cell.percentOffLabel.textColor = .white
                    cell.percentOffLabel.layer.borderColor = UIColor(red: 255/255, green: 95/255, blue: 103/255, alpha: 1.0).cgColor
                } else {
                    cell.percentOffLabel.text = " "
                }
            }
        }



       cell.isUserInteractionEnabled = true

        cell.accessoryType = .disclosureIndicator
        return cell
    }
    
    override func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        
        return self.view.frame.width / 2
    }
    
  
    override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {

        let layout = UICollectionViewFlowLayout()
        
        let controller1 = DescriptionCollectionView(collectionViewLayout: layout)

        controller1.product_id2 = (arrProduct[indexPath.section][indexPath.item].id!  as NSString).integerValue

        navigationController?.pushViewController(controller1, animated: true)

        print("list product id \(controller1.product_id2)")
    }
    
    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransition(to: size, with: coordinator)
    }
    
    override func tableView(_ tableView: UITableView, willDisplay cell: UITableViewCell, forRowAt indexPath: IndexPath) {
        
        let lastSectionIndex = tableView.numberOfSections - 1
        let lastRowIndex = tableView.numberOfRows(inSection: lastSectionIndex) - 1
        if indexPath.section ==  lastSectionIndex && indexPath.row == lastRowIndex {
            
            let spinner = UIActivityIndicatorView(activityIndicatorStyle: .gray)
            spinner.frame = CGRect(x: CGFloat(0), y: CGFloat(0), width: tableView.bounds.width, height: CGFloat(50))
            
            self.tableView.tableFooterView = spinner
            self.tableView.tableFooterView?.isHidden = false
            
            if !isInitUILoad {
                spinner.startAnimating()
                
                loadMore(complition: { (isDone) in
                    spinner.stopAnimating()
                })
            }
        }
    }
    
    
}
