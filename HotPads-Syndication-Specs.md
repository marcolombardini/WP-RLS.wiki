Welcome to the WP-RLS WordPress Real Estate Listings Syndicator Plugin Wiki
Author: Marco Lombardini  
Author URI: http://marcolombardini.com  
Version: Beta .1  
Version Date: 2/26/15

## Notes and Uses: Syndicating Feeds    

Every aggregator has different XML Specifications, each feed has required information necessary for the aggregator to populate their sites. 

For instance: 

Note: They only accept Rentals with two different categories for each.   

HotPads requires the following elements in order to accept feeds.  

`
<Company id ="company123">    
<city>     
<state>    
<unit>    
<city>    
<state>    
<zip>   
<lastUpdated>   
<street hide="true">  
<lastUpdated>     
<price>   
<Bedrooms/>   
<numFullBaths>       
<numHalfBaths>     
<contactEmail>      
<contactPhone>`

Make sure to have these elements in your template in order to process the XML file properly for acceptance.

For more information check out the [HotPads Feed Guide (PDF)](http://files.hotpads.com/+guides/RentalListingsFeedGuide.pdf)