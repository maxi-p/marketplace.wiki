### [LOGIN UNNEEDED]
[] Account Login [PAGE]

[] Register Account [PAGE]

[] Email Verification [PAGE]

[] About Us [PAGE]

[] Main Page / Products Listing [PAGE]
 - Redirects to Login, Register, User pages, View Product
    - If logged in, can redirect to Current User's page
 - Shows products being sold, contains product search

[] User Page [PAGE]
 - Components:
    - Profile Pic
    - Account Description
    - Products being sold

[] View Product [POPUP]
- Shows Product Information
- Popup for User page, Main page, current user page
- Require Login to buy.
- If Product is being sold by current user, redirect to edit product instead of buy.


### [LOGIN NEEDED]

[] Current User Page [PAGE]
- Similar to User Page
- Gives more information about products being sold.
- Show currently selling products.
- Redirect to Edit Current User

[] Current User Page [PAGE or POPUP]
- Edits current user, also have settings about products being sold.
    [GZ note - I think this should be a page instead of a popup if this page edits more than what can be seen in user page]

[] Edit Product [POPUP]
- Edits Product Information
- Popup for current user page, may be redirected from View Product
- Must be product sold buy current user

[] Create Product [POPUP]
- Edits Product Information
- Popup for current user page only
- Must be product sold buy current user
- Reuse code from Edit Product

