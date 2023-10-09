# CRC Cards

## Item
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
      <td></td>
    </tr>
    <tr>
      <td>Store a brief description</td>
      <td></td>
    </tr>
    <tr>
      <td>Store a make</td>
      <td></td>
    </tr>
    <tr>
      <td>Store a model</td>
      <td></td>
    </tr>
    <tr>
      <td>Store a serial number (if applicable)</td>
      <td></td>
    </tr>
    <tr>
      <td>Store an estimated value</td>
      <td></td>
    </tr>
    <tr>
      <td>Store a comment</td>
      <td></td>
    </tr>
  </tbody>
</table>


## ItemActivity

|Responsibilities|Collaborators|
|Display the list of Items taken from ItemList (which is stored in ItemListManager)|ItemListManager|
|Display a button that allows the user to add an Item in the list|ItemEditActivity|
|Display a button that allows the user to view/edit an Item in the list|ItemEditActivity|
|Display a button that allows the user to delete an Item in the list|ItemListManager|
