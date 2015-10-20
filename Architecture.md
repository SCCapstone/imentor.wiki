### Document included on issues page in .docx format for clearer viewing

Login page

•	usesGoogleAuthentication()

o	copy/paste code as given by google

o	getRole(string email,string password)

♣	loads user page from database

User Page

Case: Mentor

Mentor Profile Page
•	getName()

•	getPicture()

•	getContactInfo()

•	getField()

•	editProfile()

standard accessors for member variables
•	getListings(string email)

o	returns listings in table form

o	returns listings as current projects



public listings()
•	public string field

•	public int ID

•	public string listingTitle

•	public date dateStart

•	public date dateEnd

•	Details(int ID)
o	Button brings up details page

**Teacher view of public listings
+ Create()

-redirects to new listing page

+ Edit(int ID)

+ Deactivate(int ID)

** Mentor View
	+ Apply(int ID)


New Listings Page

•	public string field

•	public int ID

•	public string listingTitle

•	public date dateStart

•	public date dateEnd

+ Post(Listing)

+ Cancel()

-	redirects to home
    
Pin Page

-	public sting PIN

inputPIN(string PIN)

(redirects user to appropriate Hangout)



