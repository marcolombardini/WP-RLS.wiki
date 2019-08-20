Welcome to the WP-RLS Plugin Wiki   
Author: Marco Lombardini  
Author URI: http://marcolombardini.com  
Version: Beta 1.0  
Version Date: 2/26/15

## Notes and Uses: Syndicating Feeds 

Every aggregator has different XML Specifications, each feed has required information necessary for the aggregator to populate their sites. 

For instance: 

Zillow requires the following minimum elements in order to accept feeds. 

`
<StreetAddress/> 
<UnitNumber/>  
<City/>  
<State/>  
<Zip/>  
</Location>  
<ListingDetails>  
<Status/>  
<Price/>  
<PropertyType/>  
<Bedrooms/>  
<Bathrooms/>  
<EmailAddress/>  
<BrokerPhone/>`

Make sure to have these elements in your template in order to process the XML file properly for acceptance.

2018 Updated feed specs (Current Version)
For more information check out the [Zillow Feed Guide 2018 (PDF)]
(https://www.zillow.com/static/pdf/feeds/ZillowBrokerFeedsTechnicalSpecV1.0.20.pdf)

2017 Updated feed specs
For more information check out the [Zillow Feed Guide 2017 (PDF)]
(https://www.zillow.com/static/pdf/feeds/ZillowBrokerFeedsTechnicalSpecV1.0.5.pdf)

2015 Updated feed specs
For more information check out the [Zillow Feed Guide 2015 (PDF)]
(http://www.zillow.com/static/pdf/feeds/ZillowBrokerFeedsTechnicalSpecV1.0.18.pdf)

For more information check out the [Zillow Feed Guide 2014 (PDF)](http://www.zillow.com/static/pdf/feeds/ZillowBrokerFeedsTechnicalSpecV1.0.17.pdf)