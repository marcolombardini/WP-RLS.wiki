Welcome to the WP-RLS WordPress Real Estate Listings Syndicator Plugin Wiki 
Author: Marco Lombardini     
Author URI: http://marcolombardini.com    
Version: Beta .1     
Version Date: 2/26/15     

##Notes and Uses: Syndicating Feeds

Every aggregator has different XML Specifications, each feed has required information necessary for the aggregator to populate their sites.

For instance:

Note: They only accept exclusive listings.

LiveLovely requires the following elements in order to accept feeds.


Management: Not Required
Management tag specifies identification and contact information for all management companies found in the feed.
 
Agent : Not Required
Agent tag specifies identification and contact information for all agents/property owners/landlords found in the feed.

Properties: Required
This is the root properties’ tag of all listings in feed.
 
Property: Required
This is the root property tag of a single physical property/listing.
 
Identification: Required
Identification tag supplies all the relevant identification information for this Community.
 
REQUIRED SUBTAGS
`<PropertyID>` : Unique identifier of the property
 
OPTIONAL SUBTAGS
`<Name>`: Name/title of this property
`<ManagementID>` : References the ManagementID of a management company defined by <Management> at the beginning of the file
`<AgentID>` : References the AgentID of an agent/owner/landlord defined by <Agent> at the beginning of the file
`<Url>`   : URL of the associated website 
 
Contact: Required
Contact tag supplies contact information for this property
 
REQUIRED SUBTAGS: AT LEAST ONE OF:
`<Phone>` : Best phone number of property
`<Email>` : Email of property
 
`<Address>` : Required
Address tag supplies all elements of the property’s physical address.
 
REQUIRED SUBTAGS:
`<Street>`: The street number and street name of the Community-EXCLUDING unit number. CROSS STREETS ARE NOT PERMITTED
ex. 345 Los Feliz Boulevard
ex. 14080 Lombard Street
`<City>` : City where property is located
`<PostalCode>` : The postal code/zip of the property
`<State>` : State where property is located
 
OPTIONAL SUBTAGS:
`<Unit>` : Unit number of address, is available
ex. 130C = <Unit>130C</Unit>
ex. Apt.405 = <Unit>405</Unit>
`<DisplayAddress>` : NOT RECOMMENDED  Option to hide address from page
                    	
Details : Required
Detail tag supplies all specific details about this particular property
 
REQUIRED SUBTAGS:
`<Available>` : Specifies whether this property is currently available or not
`<Beds>` : Number of beds
`<Baths>`  : number of beds
`<Rent>` : Rent price for this property

OPTIONAL SUBTAGS:
`<Abstract>` : Description of this property
`<SquareFootage>` : Square footage of this property
`<LeaseDuration>` : Duration of lease in MONTHS
`<Deposit>` : Deposit required
`<ApplicationFee>`: Application Fee required
`<IsExclusive>`   : For use in NYC to denote Exclusive Listings Yes|No
`<AvailabilityDate>` : Used to denote the date a property is available for move-in
`<OpenHouseStart>`   : Used to denote the start time for an open house or viewing
`<OpenHouseEnd>` 	: Used to denote the end time for an open house or viewing
`<PropertyType>`  : Can accept Single-family House, Apartment, Community, Condo, Duplex, or Townhouse

ADDITIONAL OPTIONAL SUBTAGS:
`<HouseRules>` : Description of any building rules
`<GarbageIncluded>` : Yes|No
`<WaterIncluded>` : Yes|No
`<CableIncluded>` : Yes|No
`<ElectricIncluded>` : Yes|No
`<GasIncluded>` : Yes|No
`<Specials>` : Abstract of any deals, concessions, or specials being offered
`<IsFurnished>`   : Yes indicates the property can be rented furnished
`<ApplicationLink>` : Link to an online application form
`<ApplicationMaterials>` : Description of what other materials are needed to apply
`<RenterCredentialCreditScore>` : Minimum credit score needed to qualify
`<RenterCredentialIncome>` : Minimum household gross income needed to qualify
`<RenterCredentialAbstract>` : Description of any other qualification criteria

Pets : Required
Pets tag supplies information regarding animal restrictions

INSTRUCTIONS
For BOTH `<Dog-allowed>` and `<Cats-allowed>` specify whether they are permitted.
       
OPTIONAL SUBTAGS:
`<PetRent>` : Additional rent for pets
`<PetDeposit>` : Additional deposit for pets
`<PetAbstract>` : Any other comments/restrictions with pets

Amenities : Not Required
Amenities tag supplies all amenities relative to the property
 
INSTRUCTIONS
The amenities Lovely uses for its listings are listed below in full. Follow the format:
`<AmenityName>Yes|No</AmenityName>`
And complete the amenities list below for your property
                    	
Images : Required
Images tag supplies links to the property’s images.
 
REQUIRED SUBTAGS
`<Image>` : URL for an image of the Community

OPTIONAL SUBTAGS
`<FloorplanImage>` : URL for an image of the floorplan layout

Videos : Not Required
Videos tag supplies links to the property's videos.
 
REQUIRED SUBTAGS
`<Video>` : URL for a video of the property