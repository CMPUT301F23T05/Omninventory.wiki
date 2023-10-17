# Item
### Item
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Store a Date of purchase/acquisition</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a brief description</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a make</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a model</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a serial number (if applicable)</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store an estimated value</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a comment</td>
      <td>FireStoreManager</td>
    </tr>
  </tbody>
</table>


### ItemActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Display the list of Items (stored in ItemListManager)</td>
      <td>ItemListManager</td>
    </tr>
    <tr>
      <td>Display a button that allows the user to add an Item to the list</td>
      <td>ItemEditActivity (with all fields empty)</td>
    </tr>
    <tr>
      <td>Display a button that allows the user to view/edit an Item in the list</td>
      <td>ItemEditActivity</td>
    </tr>
    <tr>
      <td>Display a button that allows the user to delete an Item in the list</td>
      <td>ItemListManager</td>
    </tr>
  </tbody>
</table>

### ItemListManager
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Maintain a current list of Items</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Display relevant/truncated details of each Item</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Maintain a running sum of total estimated value of Items in the list</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Maintain a pointer to the currently "selected" Items in the list</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Allow the list of Items to be sorted by date, description, make, or estimated value in ascending or descending order</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Allow the list of Items to be filtered by date range</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Allow the list of Items to be filtered by description keywords</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Allow the list of Items to be filtered by make</td>
      <td>Item</td>
    </tr>
  </tbody>
</table>


### ItemEditActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Fill in fields with the values of the Item to be edited (leave all empty if adding an Item)</td>
      <td>Item, ItemActivity</td>
    </tr>
    <tr>
      <td>Allow user to attach photo(s) to the item</td>
      <td>PhotoGalleryActivity</td>
    </tr>
    <tr>
      <td>Display camera icon near description header to allow user to scan barcode for the item with the camera</td>
      <td>BarcodeScanActivity</td>
    </tr>
    <tr>
      <td>Display camera icon near serial number header to allow user to scan serial number for the item with the camera</td>
      <td>SerialNumberScanActivity</td>
    </tr>
    <tr>
      <td>Change any data fields of the Item</td>
      <td>Item</td>
    </tr>
    <tr>
      <td>Perform input validation on entered values</td>
      <td></td>
    </tr>
  </tbody>
</table>

# Sorting/Filtering
### SortFilterActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Dropdown to select field to sort by</td>
    <td>ItemListManager</td>
    </tr>
    <tr>
      <td>Button to filter by make</td>
    <td>ItemListManager</td>
    </tr>
    <tr>
      <td>Button to filter by date</td>
    <td>ItemListManager</td>
    </tr>
    <tr>
      <td>Button to filter by description</td>
    <td>ItemListManager</td>
    </tr>
    <tr>
      <td>Button to filter by tags</td>
    <td>Switch to FilterTagsActivity</td>
    </tr>
  </tbody>
</table>

# User

### User
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Store a unique username for each user</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Tie a unique user id to a document in firebase for that user's list of items</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store the user's first name</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store the user's last name</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store the user's email if applicable</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store the user's password</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store the user's profile picture if applicable</td>
      <td>FireStoreManager</td>
    </tr>
  </tbody>
</table>

### LoginActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Check if Username and Password Match a User in the Database</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Display a Button that Allows Switching to the Signup Screen</td>
      <td>SignupActivity</td>
    </tr>
  </tbody>
</table>

### ViewProfileActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Display the User's Full Name, Username, and Email</td>
      <td>User</td>
    </tr>
  </tbody>
</table>

### SignupActivity
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Create a New User Based on the Values Entered for First Name, Last Name, Username, Email, and Password</td>
      <td>FireStoreManager, User</td>
    </tr>
    <tr>
      <td>Display a Button that Allows Switching to the Login Screen</td>
      <td>LoginActivity</td>
    </tr>
    <tr>
      <td>Check that the Password and Confirm Password Fields Match</td>
      <td></td>
    </tr>
  </tbody>
</table>

# Databases

### FireStoreManager
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Add a New User to the Database</td>
      <td>User</td>
    </tr>
    <tr>
      <td>Retrieve All of a Given User's Items</td>
      <td>User</td>
    </tr>
    <tr>
      <td>Add an Item to a User's Collection of Items</td>
      <td>User, Item</td>
    </tr>
    <tr>
      <td>Update an Existing Item Owned by a User</td>
      <td>User, Item</td>
    </tr>
    <tr>
      <td>Remove an Existing Item Owned by a User</td>
      <td>User, Item</td>
    </tr>
  </tbody>
</table>

# Tag

### Tag
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Store the tag name</td>
      <td>FireStoreManager</td>
    </tr>
    <tr>
      <td>Store a list of items associated with this tag</td>
      <td>Item</td>
    </tr>
  </thead>
</table>

### TagListManager
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Maintain a list of tags</td>
      <td>Tag</td>
    </tr>
    <tr>
      <td>Get the number of items using each tag</td>
      <td>Tag</td>
    </tr>
    <tr>
      <td>Maintain a pointer to the currently "selected" Tags in the list</td>
      <td>Tag</td>
    </tr>
  </thead>
</table>

### TagManagerActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Show list of tags with its tag name and number of items using the tag</td>
      <td>TagListManager</td>
    </tr>
    <tr>
      <td>Display a button icon to allow user to delete selected tags</td>
      <td>TagListManager</td>
    </tr>
    <tr>
      <td>Display a button icon to allow user to add new tag</td>
      <td>Tag, TagListManager</td>
    </tr>
    <tr>
      <td>Allow user to edit tag name directly by clicking on the name field</td>
      <td>TagListManager</td>
    </tr>
    <tr>
      <td>Allow user to select a number of tags</td>
      <td>TagListManager</td>
    </tr>
  </thead>
</table>

### FilterTagsActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Shows list of tags from tag list</td>
      <td>TagListManager</td>
    </tr>
    <tr>
      <td>Allows user to check tags they want to filter items by</td>
      <td></td>
    </tr>
    <tr>
      <td>Displays checkmark icon allowing user to confirm the tags to be used for filtering items</td>
      <td>ItemActivity</td>
    </tr>
</table>

### ApplyTagsActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Allows user to configure which tags have priority when sorting items by tag</td>
      <td>TagListManager</td>
    </tr>
</table>


# Photos

### TakePhotoActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Button to Take a Picture With the Phone's Camera</td>
      <td>CameraX (or other Android camera API)</td>
    </tr>
    <tr>
      <td>Attach a Photo to an Item</td>
      <td>Item</td>
    </tr>
  </thead>
</table>

### PhotoGalleryActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Display the Device's Photo Gallery</td>
      <td>MediaStore (to access the camera roll)</td>
    </tr>
    <tr>
      <td>Attach a Photo to an Item</td>
      <td>Item</td>
    </tr>
  </thead>
</table>

# Scanning
### BarcodeScanActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Display a cancel button to allow user to cancel scan for an item</td>
      <td>ItemEditActivity</td>
    </tr>
    <tr>
      <td>Display a confirm button to allow user to identify barcode from the image taken by camera</td>
      <td>ItemEditActivity</td>
    </tr>
    <tr>
      <td>Access camera to take a picture of barcode for the item</td>
      <td>CameraX</td>
    </tr>
</table>

### SerialNumberScanActivity
<table>
  <thead>
    <tr>
       <th>Responsibilities</th>
       <th>Collaborators</th>
    </tr>
    <tr>
      <td>Display a cancel button to allow user to cancel scan for an item</td>
      <td>ItemEditActivity</td>
    </tr>
    <tr>
      <td>Display a confirm button to allow user to identify serial number from the image taken by camera</td>
      <td>ItemEditActivity</td>
    </tr>
    <tr>
      <td>Access camera to take a picture of serial number for the item</td>
      <td>CameraX</td>
    </tr>
</table>