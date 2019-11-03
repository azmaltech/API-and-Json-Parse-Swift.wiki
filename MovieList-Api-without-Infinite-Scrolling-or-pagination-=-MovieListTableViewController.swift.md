//
//  MovieListTableViewController.swift
//  MovieProject
//
//  Created by Mohammad Azmal on 2/11/19.
//  Copyright © 2019 AznazGame. All rights reserved.
//

import UIKit

class MovieListTableViewController: UITableViewController {


    
    var movies = [MovieResult]()
    var client = ClientHTTPNetworking()
    
    let kSuccessTitle = "Congratulations"
    let kErrorTitle = "Connection error"
    let kNoticeTitle = "Notice"
    let kWarningTitle = "Warning"
    let kInfoTitle = "Info"
    let kSubtitle = "You've just displayed this awesome Pop Up View"
    
    

    var myActivityIndicator: UIActivityIndicatorView!
    
    var privateList = [String]()
    
    func loadDataToTheView(){
        

      
       
        
        
        client.getData(jsonURLString: "https://api.themoviedb.org/3/movie/popular?api_key=26bd27c2f63ddd742d5bcdfe5129f5d0&page=1", jsonBody: nil) { (jsondata, error) in
            
            if error != nil{
                print("soming goning worng")
            }
            
            print(jsondata)
            
            if let  _data = jsondata{
                let movie = try? JSONDecoder().decode(MovieRootClass.self, from: _data)
                print(movie?.page)
                if let _reulst = movie?.results {
                    
                    //                    for item in _reulst {
                    //                        print(item.title)
                    //                    }
                    
                    self.movies = _reulst
                }
                
            }
            
            DispatchQueue.main.async {
              self.tableView.reloadData()
            }
          
        }
    }
    
    
    override func viewDidLoad() {
        super.viewDidLoad()

        loadDataToTheView()
        
        // Uncomment the following line to preserve selection between presentations
        // self.clearsSelectionOnViewWillAppear = false

        // Uncomment the following line to display an Edit button in the navigation bar for this view controller.
        // self.navigationItem.rightBarButtonItem = self.editButtonItem
    }

    // MARK: - Table view data source

    override func numberOfSections(in tableView: UITableView) -> Int {
        // #warning Incomplete implementation, return the number of sections
        return 1
    }

    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        // #warning Incomplete implementation, return the number of rows
        return movies.count
    }

   
    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "MovieListTableViewCell", for: indexPath) as! MovieListTableViewCell
        
        cell.ratingLabel.text = "Rating : \(String(describing: movies[indexPath.row].voteAverage!))"
        cell.movieNameLabel.text = movies[indexPath.row].title
        cell.releaseDateLabel.text = "Release Date : " + movies[indexPath.row].releaseDate!
        // "backdrop_path":"\/n6bUvigpRFqSwmPp1m2YADdbRBc.jpg",
       // cell.movieImage.image = UIImage(named: "https://image.tmdb.org/t/p/w45/zfE0R94v1E8cuKAerbskfD3VfUt.jpg")

        
//        ClientHTTPNetworkingImage.laodImage(url: URL(string: "https://image.tmdb.org/t/p/w45/zfE0R94v1E8cuKAerbskfD3VfUt.jpg")!) { (imagedata) in
        
        ClientHTTPNetworkingImage.laodImage(url: URL(string: "https://image.tmdb.org/t/p/w45"+movies[indexPath.row].backdropPath!)!) { (imagedata) in
            
            DispatchQueue.main.async {
                 cell.movieImage.image = UIImage(data: imagedata)
            }
           
        }
    
                    
        return cell
    }

    /*
    // Override to support conditional editing of the table view.
    override func tableView(_ tableView: UITableView, canEditRowAt indexPath: IndexPath) -> Bool {
        // Return false if you do not want the specified item to be editable.
        return true
    }
    */

    /*
    // Override to support editing the table view.
    override func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCell.EditingStyle, forRowAt indexPath: IndexPath) {
        if editingStyle == .delete {
            // Delete the row from the data source
            tableView.deleteRows(at: [indexPath], with: .fade)
        } else if editingStyle == .insert {
            // Create a new instance of the appropriate class, insert it into the array, and add a new row to the table view
        }    
    }
    */

    /*
    // Override to support rearranging the table view.
    override func tableView(_ tableView: UITableView, moveRowAt fromIndexPath: IndexPath, to: IndexPath) {

    }
    */

    /*
    // Override to support conditional rearranging of the table view.
    override func tableView(_ tableView: UITableView, canMoveRowAt indexPath: IndexPath) -> Bool {
        // Return false if you do not want the item to be re-orderable.
        return true
    }
    */

    /*
    // MARK: - Navigation

    // In a storyboard-based application, you will often want to do a little preparation before navigation
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        // Get the new view controller using segue.destination.
        // Pass the selected object to the new view controller.
    }
    */

}
