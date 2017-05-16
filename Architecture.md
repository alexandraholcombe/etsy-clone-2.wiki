## Classes
### Account
#### Properties
* Email
* Username

#### Methods
* Change Password
* Change Email
* Close Account
* Register

### UserProfile
#### Properties
* AccountId
* ProfilePicture
* Gender
* Birthday
* About
* FavoriteMaterials (Tags?)
* FavoriteItems
* FavoriteShops
* FirstName
* LastName
* Change FirstName
* Change LastName

#### Methods
* Change ProfilePicture
* Change Gender
* Change Birthday
* Change About
* Change FavoriteMaterials

### Address
#### Properties
* AccountId
* Country
* FullName
* Street
* StreetTwo
* ZipCode
* City
* State
* PostalCode
* Province
* IsDefault

#### Methods
* CreateAddress
* EditAddress
* DeleteAddress

### Shop (One to many, Shop to Listings)
#### Properties
* OwnerId
* Language
* Country
* Currency
* Name

#### Methods
* CreateShop
* ChangeName
* CloseShop

### Listing
#### Properties
* List of ListingPhotos
* Title
* IsHandmade (boolean)
* IsSupply (boolean)
* IsVintage (boolean)
* WhenMade (Made to order, decades)
* CategoryId(?)
* SubCategoryId(?)
* Type (Physical/Digital)
* Description
* SectionId
* Tags
* Materials
* Price
* Quantity
* Digital File

#### Methods
* CreateListing
* EditListing
* DeleteListing

### ListingPhoto
#### Properties
* Id
* IsPrimary
* Caption

#### Methods
* Id
* AddPhoto
* RemovePhoto
* EditCaption

### Tag
#### Properties
* Id
* Title

#### Methods
* CreateTag
* DeleteTag

### Category (One to many, Category to Items)
#### Properties
* Id
* Name

#### Methods
* CreateCategory
* DeleteCategory

### 

## Views
### Home
* Account NavBar
* Category NavBar
* Search
* Most Favorited?
* Shop By Category

### Search
* Items
* Filter Sidebar

### Shop
* Header
* Shop Owner
* Shop Info
* Featured Items
* All Items
* Sections
* Contact Shop Owner
* Reviews
* About
* Policies
* Search Shop

### Listing
* Shop header
* Item picture
* Add to favorites
* Add to cart box
* Overview
* Item details
* Reviews
* Shipping and Policies

### Added to cart page
* Item added
* Proceed to Checkout
* Suggested items

### Checkout - Choose Shipping Address
* List of addresses
* Modify/add addresses (modal)
* Enter payment details
* Submit payment

## Partials
## Controllers
* Home
* Listing
* Cart
* Shop
* People