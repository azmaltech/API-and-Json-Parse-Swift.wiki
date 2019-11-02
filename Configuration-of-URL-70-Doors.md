

import Foundation
import UIKit



class Configuration {
    
    
//static let BASE_URL = "http://70doors.com/mobile-app/"
    
  
    
    
    
static let SERVER = "https://70doors.com/"
    //   static let SERVER = "http://192.168.1.99/70doors.com/public/" // sir
   //static let SERVER = "http://192.168.1.247/70doors/public/"  // hasib vi
// static let SERVER = "http://192.168.1.122:8080/"  // jony dada
   
//static let SERVER = "http://192.168.1.189/70doors/public/"  // faysal vi
  // static let SERVER = "http://192.168.1.189/70doors/public/mobile-app/" // faysal vi // maybe wrong
    
 static let BASE_URL = SERVER + "mobile-app/"
    
     static let BASE_URL_IMAGE = "http://192.168.1.122:8080/"  // joni dada
    //menuBar
    static let  USER_PROFILE = BASE_URL + "user-profile-info"  // get profile
    static let USER_PROFILE_IMAGE_PATH = "http://www.70doors.com/uploads/user/"
    static let  URL_PROFILE_UPDATE = BASE_URL + "user/profile/update"  // update profile 
    
    static let WEB_LINK_ABOUT_US = "http://www.70doors.com/about-us"
    static let WEB_LINK_CONTACT_US = "http://www.70doors.com/contact-us"
    
    
    // sign event
    static let  URL_LOGIN = BASE_URL + "user/login"
    static let  URL_FACEBOOK_SIGNIN = BASE_URL + "user/facebook/login"
    static let  URL_GOOGLE_PLUS_SIGNIN = BASE_URL + "user/google/plus/login"
    static let  URL_REGISTER = BASE_URL + "user/registration"
    static let  URL_FORGET_PASSWORD = BASE_URL + "user/forget/password"
    
    //Product 
   static let  HOME_URL = BASE_URL + "home"  //  home
    static let  URL_PRODUCT_TYPE_LIST = BASE_URL + "category-list"  // category
    static let  URL_GET_PRODUCT = BASE_URL + "product-by/type"   // product list
    static let  MORE_ITEM_SELLER_URL = BASE_URL + "product-by/type"   // product list
    
    //service 
    static let  URL_SERVICE_TYPE_LIST = BASE_URL + "service-category-list"
 
    //detail
    static let  URL_PRODUCT_DETAILS = BASE_URL + "product-details" // description
      static let  MORE_ITEM_URL = BASE_URL + "product-by/seller"
    
    //shopping cart
    static let  URL_TO_ADD_CART = BASE_URL + "add-to-cart-mobile"  // add to cart
    static let SEND_ENQUIRY = BASE_URL + "send-request-quotation"
    static let  URL_TO_ADD_CART_FOR_MAINACTIVITY = BASE_URL + "cart-item-by-user"
    static let  URL_TO_ADD_CART_REMOVE = BASE_URL + "remove-cart-item"
    static let  PROMOCODE = BASE_URL + "apply-coupon"
    static let  USER_PAYMENT = BASE_URL + "cart-update"  // proceed btn click
    static let  CONFIRM_PAYMENT = BASE_URL + "payment-confirm"
  
    
    static let  ABOUT_URL = BASE_URL + "product-store-info"  // description about
    static let  ASK_URL = BASE_URL + "user-ask-question"   // ask question
    
    static let  ADD_TO_FAVORITE_PRODUCT_URL = BASE_URL + "product-add-to-favorite" // add to favorite
    static let  REMOVE_FROME_FAV_URL = BASE_URL + "product-remove-from-favorite" // add to favorite

    static let  REVIEW_URL = BASE_URL + "product-review-list"    // reviews
    static let  REVIEW_SUBMIT_URL = BASE_URL + "product-write-review"  // send rating view
    
    static let  QUESTIONS_LIST_URL = BASE_URL + "user-question-list"  // questionList
    static let  QUESTIONS_DETAILS_URL = BASE_URL + "user-question-details"  // conversation 
    static let  QUESTIONS_REPLY_URL = BASE_URL + "user-question-reply"
    static let  SEARCH_URL = BASE_URL + "product-by/type"
    static let  USER_TRANSACTION_URL = BASE_URL + "user/transaction" // transaction history
    static let  USER_TRACK_URL = BASE_URL + "user/track-order"  // track history
    static let  DEAL_NEAR_BY = BASE_URL + "product/near-by"
    // static let  FETCH_CITY_URL = BASE_URL + "city-by-country"
    static let  FETCH_CITY_URL = BASE_URL + "city-by-country-id" // me
    
    static let  COUNTRY = BASE_URL + "shipping_countries"
    
    static let  FETCH_SHIPPING_AND_TAX_DATA = BASE_URL + "shipping-tax-charge"  // shipping and tax
    //static let  QTY_URL = BASE_URL + "deal_type"  // QTY
   
    
    
    //static let  URL_STORE_LIST = BASE_URL + "user/stores"
    static let  URL_NEARBY_PRODUCT_TYPE_LIST = BASE_URL + "product/near-by"
    static let  URL_POPULARITY = BASE_URL + "product/popularity"
    static let  URL_QR_CODE_GET = BASE_URL + "product/qrcode/create"
    
    
    // store
   static let  STORE_URL = BASE_URL + "stores" // store
    static let ADD_TO_FAVOURITE_STORE_URL = BASE_URL + "add-to-favorite-store"
    static let FAVOURITE_STORE_URL = BASE_URL + "favorite-stores"  // favourite store
    static let REMOVE_FAVOURITE_STORE_URL = BASE_URL + "remove-favorite-store" // remove
    
    static let STORE_DETAILS_URL = BASE_URL + "store-details"
    
  
    static let  CUR = "SAR ";
    
    
    static let  URL_TO_SHARE = "http://parrotdeal.com/deal-show-details/"
    static let  URL_GET_ADDRESS = "http://maps.googleapis.com/maps/api/geocode/json?latlng="

    static let DEAL_URL = BASE_URL + "deals"
    static let DEAL_LIST_URL = BASE_URL + "deal_type"
  
}




//
//         http://70doors.com/mobile-app/category-list
//
//        http://70doors.com/mobile-app/product-by/type?product_type_id
//
//         http://70doors.com/mobile-app/product-by/type?product_type_id=21&page=1
//
//








