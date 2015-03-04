Welcome to the WP-RLS WordPress Real Estate Listings Syndicator Plugin Wiki
Author: Marco Lombardini  
Author URI: http://marcolombardini.com  
Version: Beta .1  
Version Date: 2/26/15

## Notes and Uses: Syndicating Feeds 

Every aggregator has different XML Specifications, each feed has required information necessary for the aggregator to populate their sites. 

For instance: 

PadLister requires the following minimum elements in order to accept feeds. 

`
	       <Listing>
		<ID></ID> 
		<Price></Price> 
		<Bedrooms></Bedrooms>
		<FullBathrooms></FullBathrooms> 
		<PartialBathrooms></PartialBathrooms>
		<CatsAllowed></CatsAllowed> 
		<SmallDogsAllowed></SmallDogsAllowed> 
		<LargeDogsAllowed></LargeDogsAllowed> 
		<Lister></Lister> 
		<PropertyType></PropertyType> 
		<ContactName></ContactName>
		<ContactEmail></ContactEmail>
		<StreetAddress></StreetAddress>
		<City></City>
		<State></State> 
		<Country></Country> 
		<PostalCode></PostalCode>
		<Description><![CDATA[]]></Description>
		<Photos>
		<Photo>
		<URL></URL>
		</Photo>
		<Photo>
		<URL></URL>
		</Photo>
		</Photos>`


Make sure to have these elements in your template in order to process the XML file properly for acceptance.

For more information login into your PadLister account.