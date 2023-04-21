# iOS MapKit Coding Tutorial
By: Prakash Lingden & Caleb Poe

## Overview
MapKit is a framework provided by Apple for building location-based apps on iOS devices. It provides developers with the ability to display map or satellite imagery within their app, call out points of interest, and determine placemark information for map coordinates.

By following this tutorial, you will create an iOS application that uses MapKit to implement a variety of map functions. The final product will display the user’s current location by zooming in on that location and marking it with a blue marker. The user will then be able to navigate the map and zoom in and out. Another feature is searching for locations to be displayed on the map. If the user searches for a city, the region displayed by the map will be moved to that city’s location. If the user searches for points of interest, such as “gas station”, the map will display all gas stations inside the region that is currently displayed.

![Screenshot](/MapKitDemo/Screenshots/GRScreenshot)

## Getting Started

To develop an iOS application with MapKit, you will need to have Xcode installed on your machine. Xcode is an IDE designed by Apple that includes a suite of software development tools for developing iOS applications.

You can download the latest version of Xcode from the App Store on your Mac or from the [Apple Developer website](https://developer.apple.com/xcode/). To use the latest features of Xcode, you will need to make sure your Mac meets the system requirements for the version of Xcode you want to install.

In addition to Xcode, you will need to have a basic understanding of the Swift programming language. You can find more information and tutorials on Swift on the [Apple Developer website](https://developer.apple.com/swift/resources/).

Once you have Xcode installed, you can create a new project by selecting "File" > "New" > "Project" from the Xcode menu, choosing "iOS" as the platform and "App" as the project template. From there, you can add the MapKit framework with the following steps:

1. Click on the project file in the Project navigator.
2. Click on the target for your app.
3. Select the “General” tab.
4. Scroll down to the “Frameworks, Libraries, and Embedded Content” section.
5. Click the “+” button to add a new framework.
6. Select “MapKit.framework” from the list of frameworks.
7. Make sure that the “Embed” option is set to “Embed & Sign”.

You can now import the MapKit framework into your Swift code by adding the following line at the top of your file:

```
import MapKit
```

Lastly, you will need to set up a property list for when we implement location permissions:

1. Click on the project file in the Project navigator.
2. Click on the target for your app.
3. Select the “Info” tab.
4. Under “Custom iOS Target Properties”, hover over “Bundle name” and click on the plus symbol to add a new property.
5. Scroll down and select “Privacy - Location When In Use Usage Description”.

Your environment should now be set up, so let’s get to coding!

## Step-By-Step Coding Instructions

1. Open the `Main.storyboard` file in your project and add a `MKMapView` component.
2. Open the `ViewController.swift` file in your project and create an outlet for the map view:

```
@IBOutlet weak var mapView: MKMapView!
```

3. Implement the `CLLocationManagerDelegate` protocol to set the initial region of the map to the user’s current location:

```
class ViewController: UIVewController, CLLocationManagerDelegate {
```

4. Add a `CLLocationManager` object inside the view controller:

```
let locationManager = CLLocationManager()
```

5. Add the following code to the `viewDidAppear()` method to implement the delegate by request the user’s location and displaying it upon authorization:

```
locationManager.delegate = self
locationManager.desiredAccuracy = kCLLocationAccuracyBest
locationManager.requestWhenInUseAuthorization()
locationManager.startUpdatingLocation()

mapView.showsUserLocation = true
```

6. Add the following function to set the initial map region to the user’s location:

```
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    guard let userLocation = locations.last else { return }

    let initialRegion = MKCoordinateRegion(center: userLocation.coordinate, span: MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1))
    mapView.setRegion(initialRegion, animated: false)

    locationManager.stopUpdatingLocation()
}
```

7. Add a `UISearchBar` component to the main storyboard.
8. Create an outlet for the search bar in the view controller:

```
@IBOutlet weak var searchBar: UISearchBar!
```

9. Implement the `UISearchBarDelegate` protocol to allow searching for locations on the map:

```
class ViewController: UIViewController, CLLocationManagerDelegate, UISearchBarDelegate {
```

10. Add the following line inside the `viewDidLoad()` to set up the delegate:

```
searchBar.delegate = self
```

11. Add the following function to implement the searching feature:

```
func searchBarSearchButtonClicked(_ searchBar: UISearchBar) {
    searchBar.resignFirstResponder()

    let searchRequest = MKLocalSearch.Request()
    searchRequest.naturalLanguageQuery = searchBar.text

    let search = MKLocalSearch(request: searchRequest)
    search.start { response, error in
        if let error = error {
            print("Error searching for location: \(error.localizedDescription)")
            return
        }

        guard let mapItem = response?.mapItems.first else {
            print("No locations found")
            return
        }

        let region = MKCoordinateRegion(center: mapItem.placemark.coordinate, span: MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1))
        self.mapView.setRegion(region, animated: true)
    }
}

```

12. Inside the `searchBarSearchButtonClicked()` function of the view controller, add a pin annotation to mark the searched location(s):

```
self.mapView.removeAnnotations(self.mapView.annotations)

for mapItem in response!.mapItems {
    let annotation = MKPointAnnotation()
    annotation.coordinate = mapItem.placemark.coordinate
    annotation.title = mapItem.name
    self.mapView.addAnnotation(annotation)
}
```

13. To enable zooming in and out with a pinch gesture, add a UIPinchGestureRecognizer to the main storyboard.
14. Add the following function to the view controller to implement the pinch gesture:

```
@objc func handlePinchGesture(_ gestureRecognizer: UIPinchGestureRecognizer) {
    if gestureRecognizer.state == .changed {
        let scale = gestureRecognizer.scale
        let region = mapView.region
        let span = MKCoordinateSpan(latitudeDelta: region.span.latitudeDelta / Double(scale), longitudeDelta: region.span.longitudeDelta / Double(scale))
        let adjustedRegion = MKCoordinateRegion(center: region.center, span: span)

        mapView.setRegion(adjustedRegion, animated: false)
        gestureRecognizer.scale = 1.0
    }
}
```

## Further Discussion/Conclusion

In this tutorial, you learned the basic functionality of iOS MapKit by creating a simple app that displays the user’s location and allows them to search for other locations and landmarks. This application is very basic, but it should give you a good starting point on your MapKit adventures. We hope this tutorial provided a valuable insight on the endless possibilities offered by iOS MapKit.

There are plenty of additional features offered by MapKit that this tutorial did not discuss, so feel free to do your own research and add to your skillset. There are also alternative ways to accomplish some of the features we used in this tutorial. One suggestion for further exploration is adding custom annotations to display more information about a location. You could also add route information to the map to display directions between two locations.

Demo App GitHub Repository: https://github.com/calebpoe00/MapKitDemo

## See Also

* https://developer.apple.com/documentation/mapkit
* https://www.kodeco.com/7738344-mapkit-tutorial-getting-started
* https://iosapptemplates.com/blog/swift-programming/mapkit-tutorial
* https://tiannahenrylewis.medium.com/mapkit-drawing-a-route-on-a-map-swift-uikit-1c851d754617 